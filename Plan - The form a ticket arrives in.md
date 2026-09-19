# The form a ticket arrives in — implementation plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development
> (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps
> use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Ticket templates at two levels — the ones Kanso ships and the ones a team writes
— that pre-fill the composer and change nothing that already exists.

**Architecture:** One table plus a category join table. The body is a `jsonb` literal
naming labels and custom fields *by name*; a server endpoint resolves those names against a
team and reports what did not resolve. The composer folds: unchanged until a template is
chosen, unfolded with a description, labels and fields once one is. No service on the
creation path learns about templates — `TicketService` is not touched.

**Tech Stack:** Kotlin / Spring Boot / Exposed / Flyway / Postgres 16 on the API side;
Next, React, TanStack Query, Vitest on the web side; Playwright for e2e; Testcontainers for
the Kotlin tests.

**Spec:** [The form a ticket arrives in](https://github.com/Tykok/Kanso/wiki/Spec---The-form-a-ticket-arrives-in)

## Global Constraints

- **Hand-formatted at 100 columns. Never run a formatter.** No prettier, no ktlint, no
  reformat-on-save. One formatter run is a whole-repository diff nobody can review.
- **Code, comments, commit messages and PR bodies in English.**
- **Comments explain *why*.** A comment restating the line below it is noise. Read the
  neighbours before writing one.
- **Flyway owns the schema.** A merged migration is immutable. This plan claims `V43`;
  **re-check the highest `V` on `main` immediately before each commit that touches
  migrations** — another branch merging one while this is open is what `V36`'s header
  carries a scar about. **`V32` does not exist and must not be created.**
- **Node 22** for anything under `apps/web`. Under Node 20.14 pnpm silently skips the
  rolldown binding and Vitest dies on a missing `@rolldown/binding-*`.
- **Testcontainers needs a Docker daemon up** for `./gradlew test`.
- **Never run the e2e suite against the default `kanso` compose project** — it shares the
  Postgres holding the real roadmap. Use `docker compose -p kanso_e2e up -d --build --wait`.
  Never `down -v` on the default project.
- Branch: `feat/ticket-templates`, cut from `main`.

---

## File Structure

**API — created**

| File | Responsibility |
|---|---|
| `db/migration/V43__ticket_templates.sql` | The two tables, the two partial unique indexes, the four seeds |
| `db/TicketTemplateTables.kt` | Exposed's view of them. Its own file, not more objects in `Tables.kt` |
| `domain/TicketTemplate.kt` | `TicketTemplate`, `TemplateBody`, `ResolvedTemplate` |
| `repo/TicketTemplateRepository.kt` | Rows in, rows out, plus the categories |
| `service/TemplateBodyCodec.kt` | `jsonb` ↔ `TemplateBody`, and the shape rules |
| `service/TicketTemplateService.kt` | CRUD and the two-level guard |
| `service/TemplateResolver.kt` | Names → ids against a team, and `unresolved` |
| `api/TicketTemplateController.kt` | DTOs and six routes |

**API — modified**

- nothing. `TicketService`, `TicketAccess`, `ReadOnlySeat` are all untouched, and the
  absence of a `ReadOnlySeat` entry is what refuses a viewer.

**Web — created**

| File | Responsibility |
|---|---|
| `lib/api/templates.ts` | Types and the six calls |
| `lib/queries/templates.ts` | Query keys, hooks, invalidation |
| `lib/template-fill.ts` | The composer's bookkeeping, pure and tested alone |
| `components/template-picker.tsx` | The footer control |
| `components/settings/templates-section.tsx` | The settings screen |

**Web — modified**

- `lib/api/core.ts` — `description` joins `createTicket`'s body type
- `lib/api/index.ts`, `lib/queries/index.ts` — re-exports
- `components/composer.tsx` — the fold, and `newTicketBody` carrying a description
- `components/ticket-labels.tsx`, `components/ticket-fields.tsx` — a controlled mode
- `components/settings/panel.tsx` — one section registered

**e2e — created:** `e2e/tests/31-ticket-templates.spec.ts`

---

## Task 1: The schema

**Files:**
- Create: `apps/api/src/main/resources/db/migration/V43__ticket_templates.sql`
- Create: `apps/api/src/main/kotlin/dev/kanso/db/TicketTemplateTables.kt`
- Test: `apps/api/src/test/kotlin/dev/kanso/repo/TicketTemplateSchemaTest.kt`

**Interfaces:**
- Produces: `TicketTemplates` and `TicketTemplateCategories` Exposed objects, columns
  `id`, `teamId`, `name`, `summary`, `body`, `createdAt`, `updatedAt` and
  `templateId`, `name`.

- [ ] **Step 1: Re-check the migration number**

```bash
git -C . fetch origin main --quiet
git ls-tree --name-only origin/main apps/api/src/main/resources/db/migration/ | sort -V | tail -3
```

Expected: the highest is `V42__oauth_tokens_are_hashed.sql`. If a `V43` has appeared, this
plan's migration becomes `V44` and every mention of `V43` below moves with it. **Do not
take `V32`** — the gap between `V31` and `V33` is deliberate dead space; an instance
already migrated past 32 would refuse a later-arriving one under Flyway's default.

- [ ] **Step 2: Write the failing test**

Create `apps/api/src/test/kotlin/dev/kanso/repo/TicketTemplateSchemaTest.kt`:

```kotlin
package dev.kanso.repo

import dev.kanso.PostgresTest
import dev.kanso.db.TicketTemplates
import org.jetbrains.exposed.v1.jdbc.insert
import org.jetbrains.exposed.v1.jdbc.selectAll
import org.springframework.transaction.annotation.Transactional
import java.time.OffsetDateTime
import java.util.UUID
import kotlin.test.Test
import kotlin.test.assertEquals
import kotlin.test.assertFailsWith

/**
 * The two partial unique indexes, which are the whole reason this file exists.
 *
 * A plain `UNIQUE (team_id, name)` would pass every test anybody thinks to write about a
 * team's templates and silently allow four instance templates called `Bug`, because in SQL
 * `NULL` is not equal to `NULL`. That case is the first test below, and it is the one a
 * reviewer should look for.
 */
@Transactional
class TicketTemplateSchemaTest : PostgresTest() {

	private fun insert(teamId: UUID?, name: String) = TicketTemplates.insert {
		it[TicketTemplates.id] = UUID.randomUUID()
		it[TicketTemplates.teamId] = teamId
		it[TicketTemplates.name] = name
		it[TicketTemplates.summary] = null
		it[TicketTemplates.body] = "{}"
		it[TicketTemplates.createdAt] = OffsetDateTime.now()
		it[TicketTemplates.updatedAt] = OffsetDateTime.now()
	}

	@Test
	fun `two instance templates cannot share a name`() {
		insert(null, "Bug ${UUID.randomUUID()}".take(12))
		val name = "Duplicate ${UUID.randomUUID()}"
		insert(null, name)
		assertFailsWith<Exception> { insert(null, name) }
	}

	@Test
	fun `Kanso ships four instance templates`() {
		val shipped = TicketTemplates.selectAll()
			.where { TicketTemplates.teamId eq null }
			.map { it[TicketTemplates.name] }
		assertEquals(
			listOf("Bug", "Chore", "Customer request", "Feature"),
			shipped.filter { it in setOf("Bug", "Chore", "Customer request", "Feature") }.sorted(),
		)
	}
}
```

- [ ] **Step 3: Run it to watch it fail**

```bash
cd apps/api && ./gradlew test --tests 'dev.kanso.repo.TicketTemplateSchemaTest'
```

Expected: FAIL — `TicketTemplates` is unresolved.

- [ ] **Step 4: Write the migration**

Create `apps/api/src/main/resources/db/migration/V43__ticket_templates.sql`:

```sql
-- A shape a ticket can start in, at two levels.
--
-- The composer already seeds every new ticket from wherever you were standing, and
-- `creation-seed.ts` says in its own header that each value it places is a *suggestion*
-- that the dialog leaves editable. A template is that, larger: a title begun, a description
-- with its headings already written, a priority, a label. Nothing here enforces anything and
-- nothing here is written to a ticket — the composer fills a form, the person edits it, and
-- the ordinary creation path runs unchanged.
--
-- ---------------------------------------------------------------------------
-- `team_id` nullable, which `V35` refused for custom fields — and the refusal was right
-- there and does not reach here.
--
-- V35's header says an instance-wide *field* would be "an object with no owner: anybody who
-- may write anywhere could add a column to everybody's board". That is true because a field
-- changes the shape of every ticket in a team that already exists: define `Severity` and
-- every board, every detail panel and every MCP response grows a slot, retroactively, for
-- work filed months ago.
--
-- A template changes nothing that exists. It is a row in a picker. Choosing it fills a form
-- somebody is looking at and can edit; not choosing it means it may as well not be there.
-- The blast radius of a bad instance template is one bad suggestion in a list, which
-- somebody deletes. The blast radius of a bad instance field is every ticket in the
-- instance. So the boundary V35 was protecting is real and is not crossed here, and the two
-- migrations are one consistent position rather than two moods.
--
-- The smaller argument, which is also decisive: Kanso ships templates, and a fresh instance
-- has no team to ship them into. Either they belong to the instance, or the first team
-- created gets them seeded and the second does not.
-- ---------------------------------------------------------------------------
CREATE TABLE ticket_templates (
  id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),

  -- NULL is the instance level: available in every team, editable by an instance admin.
  -- Set is a team's own, and the cascade is `labels`': the team going away takes its
  -- configuration with it.
  team_id    UUID REFERENCES teams(id) ON DELETE CASCADE,

  name       TEXT NOT NULL,

  -- The line drawn under the name in the picker. Nullable because a template whose name
  -- says the whole of it does not owe anybody a second sentence.
  summary    TEXT,

  -- The pre-fill, as one jsonb literal. A `ticket_template_fields` table was the other
  -- option and `V9` already answered it for document templates: a template is "read whole,
  -- copied whole, never edited a row at a time". Its *shape* is enforced by
  -- `TemplateBodyCodec` rather than by a CHECK, the same split `user_preferences.shortcuts`
  -- makes, because no constraint can reach inside a document to ask whether `priority` is
  -- one of five words.
  body       JSONB NOT NULL DEFAULT '{}'::jsonb,

  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Two partial indexes and not one `UNIQUE (team_id, name)`, and the difference is the whole
-- correctness of this table: in SQL `NULL` is not equal to `NULL`, so a plain composite
-- unique would let an instance admin create four templates all called `Bug` and the database
-- would agree with every one of them. The partial index is what actually says "one `Bug` at
-- instance level".
CREATE UNIQUE INDEX ticket_templates_team_name_uq
  ON ticket_templates (team_id, name) WHERE team_id IS NOT NULL;
CREATE UNIQUE INDEX ticket_templates_instance_name_uq
  ON ticket_templates (name) WHERE team_id IS NULL;

CREATE INDEX ticket_templates_team_idx ON ticket_templates (team_id);

-- Across the two levels a name may repeat, on purpose: a team that dislikes Kanso's `Bug`
-- writes its own, and the picker shows both under their level headings. Nothing resolves the
-- shadowing automatically — deciding which one to hide is a decision the team already made
-- by writing theirs, and hiding Kanso's on their behalf would be a second one nobody asked
-- for.

-- ---------------------------------------------------------------------------
-- Categories: free text, many per template, managed by nobody.
--
-- A single `category TEXT` column would group the picker into a clean tree and would be less
-- to build. It also forces a false choice the first time somebody writes a template that is
-- both `Engineering` and `Urgent`. Labels on tickets made the same ruling for the same
-- reason. The picker pays for it by filtering rather than grouping — a template with three
-- categories would otherwise appear three times in one list.
--
-- No `categories` table and no id: a category exists exactly as long as some template names
-- it, and a screen administering a list with no independent existence would be a screen
-- administering nothing.
-- ---------------------------------------------------------------------------
CREATE TABLE ticket_template_categories (
  template_id UUID NOT NULL REFERENCES ticket_templates(id) ON DELETE CASCADE,
  name        TEXT NOT NULL,
  PRIMARY KEY (template_id, name)
);

-- ---------------------------------------------------------------------------
-- Four seeds, and they are seeds rather than fixtures.
--
-- Nothing looks them up by name, no test asserts their content beyond their existence, and
-- an instance that deletes all four is in a perfectly valid state. This is the one place
-- this design departs from `doc_templates`, whose rows `DocTemplateRepository.findBySlug`
-- addresses directly and which therefore cannot be deleted.
--
-- The label names they carry are guesses about what a team is likely to have. A guess that
-- misses is not a failure here: `TemplateResolver` reports it as unresolved and the composer
-- says so out loud, which is the behaviour these seeds are also there to demonstrate.
-- ---------------------------------------------------------------------------
INSERT INTO ticket_templates (team_id, name, summary, body) VALUES
  (NULL, 'Bug', 'Something is broken, with the steps to see it',
   '{"title": "[Bug] ", "priority": "high", "labels": ["bug"], "description":'
   || ' "## What happens\n\n## What should happen\n\n## How to reproduce\n\n1. \n"}'),
  (NULL, 'Feature', 'Something new, with the reason it is wanted',
   '{"priority": "medium", "description":'
   || ' "## What this is for\n\n## What it should do\n\n## Out of scope\n"}'),
  (NULL, 'Chore', 'Maintenance nobody will notice until it is missing',
   '{"priority": "low", "labels": ["chore"], "description":'
   || ' "## What needs doing\n\n## Why now\n"}'),
  (NULL, 'Customer request', 'Something somebody outside the team asked for',
   '{"title": "[Request] ", "priority": "medium", "description":'
   || ' "## Who asked\n\n## What they asked for\n\n## What they are trying to do\n"}');

INSERT INTO ticket_template_categories (template_id, name)
SELECT id, 'Engineering' FROM ticket_templates
 WHERE team_id IS NULL AND name IN ('Bug', 'Chore');
INSERT INTO ticket_template_categories (template_id, name)
SELECT id, 'Product' FROM ticket_templates
 WHERE team_id IS NULL AND name IN ('Feature', 'Customer request');
```

- [ ] **Step 5: Write the Exposed view**

Create `apps/api/src/main/kotlin/dev/kanso/db/TicketTemplateTables.kt`:

```kotlin
package dev.kanso.db

import dev.kanso.docs.JsonbColumnType
import org.jetbrains.exposed.v1.core.Column
import org.jetbrains.exposed.v1.core.Table
import org.jetbrains.exposed.v1.core.java.javaUUID
import org.jetbrains.exposed.v1.javatime.timestampWithTimeZone

/**
 * Exposed's view of `V43`. Its own file for the reason `CustomFieldTables.kt` is one:
 * `Tables.kt` is past the length at which the maintainer stops re-reading a file.
 *
 * [TicketTemplates.body] goes through [JsonbColumnType] rather than `text()` because it is
 * written by Exposed's own `insert` and `update`, and the driver refuses a varchar parameter
 * for a jsonb column. Same conclusion as `custom_fields.options` and `doc_blocks.content`.
 */
private fun Table.jsonb(name: String): Column<String> = registerColumn(name, JsonbColumnType())

object TicketTemplates : Table("ticket_templates") {
	val id = javaUUID("id")

	/** Null is the instance level. `V43`'s header argues why that is allowed here. */
	val teamId = javaUUID("team_id").nullable()
	val name = text("name")
	val summary = text("summary").nullable()

	/** A `TemplateBody`, encoded by `TemplateBodyCodec` and by nothing else. */
	val body = jsonb("body")
	val createdAt = timestampWithTimeZone("created_at")
	val updatedAt = timestampWithTimeZone("updated_at")
	override val primaryKey = PrimaryKey(id)
}

object TicketTemplateCategories : Table("ticket_template_categories") {
	val templateId = javaUUID("template_id")
	val name = text("name")
	override val primaryKey = PrimaryKey(templateId, name)
}
```

- [ ] **Step 6: Run the test to watch it pass**

```bash
cd apps/api && ./gradlew test --tests 'dev.kanso.repo.TicketTemplateSchemaTest'
```

Expected: PASS, both tests.

- [ ] **Step 7: Commit**

Re-check the migration number one last time before this commit.

```bash
git add apps/api/src/main/resources/db/migration/V43__ticket_templates.sql \
        apps/api/src/main/kotlin/dev/kanso/db/TicketTemplateTables.kt \
        apps/api/src/test/kotlin/dev/kanso/repo/TicketTemplateSchemaTest.kt
git commit -m "feat(api): a shape a ticket can start in, at two levels

NULL team_id is the instance level, which V35 refused for custom fields. The
refusal was right there and does not reach here: a field changes every ticket
that already exists, a template changes a row in a picker.

Two partial unique indexes rather than UNIQUE (team_id, name) — NULL is not
equal to NULL, so the composite would have allowed four instance Bugs.

Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>"
```

---

## Task 2: The body, and the rules its shape obeys

**Files:**
- Create: `apps/api/src/main/kotlin/dev/kanso/domain/TicketTemplate.kt`
- Create: `apps/api/src/main/kotlin/dev/kanso/service/TemplateBodyCodec.kt`
- Test: `apps/api/src/test/kotlin/dev/kanso/service/TemplateBodyCodecTest.kt`

**Interfaces:**
- Consumes: nothing from Task 1 but the tables' existence.
- Produces:
  - `data class TemplateBody(title: String?, description: String?, priority: TicketPriority?, estimate: Int?, labels: List<String>, fields: Map<String, String>)`
  - `data class TicketTemplate(id: UUID, teamId: UUID?, name: String, summary: String?, body: TemplateBody, categories: List<String>, createdAt: OffsetDateTime, updatedAt: OffsetDateTime)`
  - `TemplateBodyCodec.decode(raw: String): TemplateBody`
  - `TemplateBodyCodec.encode(body: TemplateBody): String`

- [ ] **Step 1: Write the failing test**

Create `apps/api/src/test/kotlin/dev/kanso/service/TemplateBodyCodecTest.kt`:

```kotlin
package dev.kanso.service

import dev.kanso.domain.TemplateBody
import dev.kanso.domain.TicketPriority
import tools.jackson.databind.ObjectMapper
import kotlin.test.Test
import kotlin.test.assertEquals
import kotlin.test.assertFailsWith
import kotlin.test.assertNull

/**
 * The shape rules, which are in Kotlin because a CHECK cannot reach inside a document.
 *
 * The distinction the first two tests draw is the one worth keeping: an *absent* key means
 * "do not pre-fill this" and leaves the composer's own seeding alone, while a present empty
 * string means "start this field blank". A codec that collapsed them would make it
 * impossible to write a template that carries only a description.
 */
class TemplateBodyCodecTest {

	private val codec = TemplateBodyCodec(ObjectMapper())

	@Test
	fun `an absent key is not an empty one`() {
		val body = codec.decode("""{"description": "## What happens\n"}""")
		assertNull(body.title)
		assertEquals("## What happens\n", body.description)
		assertNull(body.priority)
		assertEquals(emptyList(), body.labels)
	}

	@Test
	fun `an empty string is a value`() {
		assertEquals("", codec.decode("""{"title": ""}""").title)
	}

	@Test
	fun `a priority outside the vocabulary is refused by name`() {
		val failure = assertFailsWith<BadRequestException> {
			codec.decode("""{"priority": "burning"}""")
		}
		assertEquals(true, failure.message!!.contains("urgent"))
	}

	@Test
	fun `an estimate off the scale is refused`() {
		assertFailsWith<BadRequestException> { codec.decode("""{"estimate": 7}""") }
	}

	@Test
	fun `labels are trimmed, de-duplicated case-insensitively, and bounded`() {
		val body = codec.decode("""{"labels": ["  bug ", "BUG", "chore"]}""")
		assertEquals(listOf("bug", "chore"), body.labels)
	}

	@Test
	fun `a round trip through encode and decode is the identity`() {
		val body = TemplateBody(
			title = "[Bug] ",
			description = "## What happens\n",
			priority = TicketPriority.HIGH,
			estimate = 3,
			labels = listOf("bug"),
			fields = mapOf("Severity" to "major"),
		)
		assertEquals(body, codec.decode(codec.encode(body)))
	}

	@Test
	fun `a body is not a place to put a novel`() {
		val long = "x".repeat(20_001)
		assertFailsWith<BadRequestException> { codec.decode("""{"description": "$long"}""") }
	}
}
```

- [ ] **Step 2: Run it to watch it fail**

```bash
cd apps/api && ./gradlew test --tests 'dev.kanso.service.TemplateBodyCodecTest'
```

Expected: FAIL — `TemplateBody` and `TemplateBodyCodec` are unresolved.

- [ ] **Step 3: Write the domain types**

Create `apps/api/src/main/kotlin/dev/kanso/domain/TicketTemplate.kt`:

```kotlin
package dev.kanso.domain

import java.time.OffsetDateTime
import java.util.UUID

/**
 * What a template puts in the composer.
 *
 * **Every field is optional and null means "do not pre-fill this".** That is not the same
 * as an empty string: `title = ""` says the composer's title starts blank, and `title =
 * null` says the composer's own seeding decides. The distinction is what lets a template
 * carry a description and leave everything else to the ordinary creation path, and a codec
 * that collapsed the two would take that away.
 *
 * [labels] and [fields] name **words, not identifiers**, and that is forced rather than
 * chosen: an instance template is written before any team exists, so there is no `label_id`
 * for it to hold. It is also the better answer for a team template, because an id would
 * have to be either cascaded on delete — silently losing part of the template — or blocked,
 * making a label undeletable because a template mentions it. `TemplateResolver` is where a
 * name becomes a row.
 *
 * There is no `status`, no `projectId` and no `assigneeIds`. Status because a template
 * spans teams whose vocabularies differ and "which column does a new ticket start in" is
 * already answered by the team's first status. Project and assignee because both are
 * decisions about this particular piece of work — a template that pre-assigns somebody
 * files work onto a person who never saw it.
 */
data class TemplateBody(
	val title: String? = null,
	val description: String? = null,
	val priority: TicketPriority? = null,
	/** Points, off [EffortPoints.SCALE]. */
	val estimate: Int? = null,
	/** Label names, lower-cased and de-duplicated by the codec. */
	val labels: List<String> = emptyList(),
	/** Custom field name to its value, as the field's own type will read it. */
	val fields: Map<String, String> = emptyMap(),
)

/**
 * A template, at whichever of the two levels it lives.
 *
 * [teamId] null is the instance level — see `V43`'s header for why that is permitted here
 * when `V35` refused it for a custom field.
 */
data class TicketTemplate(
	val id: UUID,
	val teamId: UUID?,
	val name: String,
	val summary: String?,
	val body: TemplateBody,
	val categories: List<String>,
	val createdAt: OffsetDateTime,
	val updatedAt: OffsetDateTime,
)
```

- [ ] **Step 4: Write the codec**

Create `apps/api/src/main/kotlin/dev/kanso/service/TemplateBodyCodec.kt`:

```kotlin
package dev.kanso.service

import dev.kanso.domain.EffortPoints
import dev.kanso.domain.TemplateBody
import dev.kanso.domain.TicketPriority
import org.springframework.stereotype.Component
import tools.jackson.databind.ObjectMapper

/**
 * `jsonb` in, [TemplateBody] out, and the shape rules on the way through.
 *
 * The rules live here rather than in a CHECK for the reason `user_preferences.shortcuts`
 * gives: no constraint can reach inside a document to ask whether `priority` is one of five
 * words. The column is still `NOT NULL` and still jsonb, so the database refuses a row that
 * is not a document at all; this refuses one that is not a *template*.
 *
 * Refusals name the vocabulary, following `EffortPoints.from` and `parse` in `Model.kt`: a
 * settings screen that says "invalid" has told somebody nothing they can act on.
 */
@Component
class TemplateBodyCodec(private val json: ObjectMapper) {

	/**
	 * Twenty thousand characters of description, which is roughly eight pages.
	 *
	 * Bounded at all because this document is read into memory on every listing of a team's
	 * templates, and because a template is a *skeleton* — the day somebody pastes a
	 * specification into one, the picker is loading it for every person pressing `c`. Not
	 * bounded tightly, because a genuinely long checklist is a legitimate template and a
	 * limit that refuses one is a limit people work around by putting it somewhere worse.
	 */
	private val maxText = 20_000

	@Suppress("UNCHECKED_CAST")
	fun decode(raw: String): TemplateBody {
		val map = json.readValue(raw, Map::class.java) as Map<String, Any?>
		return TemplateBody(
			title = text(map, "title"),
			description = text(map, "description"),
			// Parsed through the same `from` the wire uses everywhere else, so a template and
			// a ticket cannot disagree about what `high` means.
			priority = (map["priority"] as String?)?.let {
				runCatching { TicketPriority.from(it) }.getOrElse { _ ->
					throw BadRequestException(
						"Unknown priority '$it' (expected one of " +
							TicketPriority.entries.joinToString { p -> p.wire } + ")",
					)
				}
			},
			estimate = (map["estimate"] as Number?)?.toInt()?.let {
				runCatching { EffortPoints.from(it) }.getOrElse { failure ->
					throw BadRequestException(failure.message ?: "Bad estimate")
				}
			},
			labels = names(map["labels"]),
			fields = fields(map["fields"]),
		)
	}

	fun encode(body: TemplateBody): String {
		// Absent rather than null-valued, so that a decode of this string produces the same
		// object: the codec reads an absent key as "do not pre-fill" and a `null` as the
		// same thing, but a document full of explicit nulls is one a human editing the
		// column by hand would misread as "this template clears the title".
		val map = buildMap<String, Any> {
			body.title?.let { put("title", it) }
			body.description?.let { put("description", it) }
			body.priority?.let { put("priority", it.wire) }
			body.estimate?.let { put("estimate", it) }
			if (body.labels.isNotEmpty()) put("labels", body.labels)
			if (body.fields.isNotEmpty()) put("fields", body.fields)
		}
		return json.writeValueAsString(map)
	}

	private fun text(map: Map<String, Any?>, key: String): String? {
		val value = map[key] ?: return null
		if (value !is String) throw BadRequestException("Template $key must be text")
		if (value.length > maxText) {
			throw BadRequestException("Template $key is longer than $maxText characters")
		}
		return value
	}

	/**
	 * Trimmed, lower-cased, de-duplicated, order preserved.
	 *
	 * Lower-cased *here* rather than at resolution time so that the stored document and the
	 * comparison agree by construction: a template holding both `Bug` and `bug` would
	 * otherwise resolve to the same label twice and put it on the ticket once, which reads
	 * as a bug in the resolver rather than in the template somebody typed.
	 */
	@Suppress("UNCHECKED_CAST")
	private fun names(value: Any?): List<String> {
		if (value == null) return emptyList()
		if (value !is List<*>) throw BadRequestException("Template labels must be a list of names")
		if (value.size > 20) throw BadRequestException("A template may name at most 20 labels")
		return (value as List<Any?>)
			.map { it as? String ?: throw BadRequestException("Template labels must be a list of names") }
			.map { it.trim().lowercase() }
			.filter { it.isNotEmpty() }
			.distinct()
	}

	@Suppress("UNCHECKED_CAST")
	private fun fields(value: Any?): Map<String, String> {
		if (value == null) return emptyMap()
		if (value !is Map<*, *>) throw BadRequestException("Template fields must be a name-to-value map")
		if (value.size > 20) throw BadRequestException("A template may name at most 20 fields")
		return (value as Map<Any?, Any?>).entries.associate { (key, raw) ->
			val name = (key as? String)?.trim()
				?: throw BadRequestException("Template field names must be text")
			// Stringified rather than typed: the *definition* owns the type, and this side has
			// no team to ask which definition applies. `TemplateResolver` is where the value
			// meets `FieldValueCodec` and is accepted or reported as unresolved.
			name to (raw?.toString() ?: "")
		}
	}
}
```

- [ ] **Step 5: Run the test to watch it pass**

```bash
cd apps/api && ./gradlew test --tests 'dev.kanso.service.TemplateBodyCodecTest'
```

Expected: PASS, six tests.

- [ ] **Step 6: Commit**

```bash
git add apps/api/src/main/kotlin/dev/kanso/domain/TicketTemplate.kt \
        apps/api/src/main/kotlin/dev/kanso/service/TemplateBodyCodec.kt \
        apps/api/src/test/kotlin/dev/kanso/service/TemplateBodyCodecTest.kt
git commit -m "feat(api): a template body is a literal with rules a CHECK cannot reach

An absent key means do not pre-fill; an empty string means start blank. A codec
that collapsed the two would make a description-only template unwritable.

Labels are lower-cased on the way in rather than at resolution, so a template
holding both Bug and bug cannot resolve to one label twice.

Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>"
```

---

## Task 3: The repository

**Files:**
- Create: `apps/api/src/main/kotlin/dev/kanso/repo/TicketTemplateRepository.kt`
- Test: extends `apps/api/src/test/kotlin/dev/kanso/repo/TicketTemplateSchemaTest.kt`

**Interfaces:**
- Consumes: `TicketTemplates`, `TicketTemplateCategories` (Task 1); `TemplateBodyCodec`,
  `TicketTemplate`, `TemplateBody` (Task 2).
- Produces:
  - `findById(id: UUID): TicketTemplate?`
  - `available(teamId: UUID?): List<TicketTemplate>` — instance templates plus that team's
  - `findByName(teamId: UUID?, name: String): TicketTemplate?`
  - `insert(template: TicketTemplate): TicketTemplate`
  - `update(id: UUID, name: String, summary: String?, body: TemplateBody, categories: List<String>): TicketTemplate`
  - `delete(id: UUID)`

- [ ] **Step 1: Add the failing tests**

Append to `TicketTemplateSchemaTest.kt` — and add `@Autowired lateinit var templates:
TicketTemplateRepository` plus `import org.springframework.beans.factory.annotation.Autowired`
at the top of the class:

```kotlin
	@Test
	fun `available returns the instance templates when there is no team`() {
		val names = templates.available(null).map { it.name }
		assertEquals(true, names.contains("Bug"))
		assertEquals(true, templates.available(null).all { it.teamId == null })
	}

	@Test
	fun `a category travels with its template and is replaced wholesale on update`() {
		val made = templates.insert(
			TicketTemplate(
				id = UUID.randomUUID(), teamId = null,
				name = "Spike ${UUID.randomUUID()}", summary = null,
				body = TemplateBody(description = "## Question\n"),
				categories = listOf("Engineering", "Research"),
				createdAt = OffsetDateTime.now(), updatedAt = OffsetDateTime.now(),
			),
		)
		assertEquals(listOf("Engineering", "Research"), made.categories)

		val edited = templates.update(
			made.id, made.name, "now with a summary", made.body, listOf("Research"),
		)
		assertEquals(listOf("Research"), edited.categories)
		assertEquals(listOf("Research"), templates.findById(made.id)!!.categories)
	}
```

- [ ] **Step 2: Run them to watch them fail**

```bash
cd apps/api && ./gradlew test --tests 'dev.kanso.repo.TicketTemplateSchemaTest'
```

Expected: FAIL — `TicketTemplateRepository` is unresolved.

- [ ] **Step 3: Write the repository**

Create `apps/api/src/main/kotlin/dev/kanso/repo/TicketTemplateRepository.kt`:

```kotlin
package dev.kanso.repo

import dev.kanso.db.TicketTemplateCategories
import dev.kanso.db.TicketTemplates
import dev.kanso.domain.TemplateBody
import dev.kanso.domain.TicketTemplate
import dev.kanso.service.TemplateBodyCodec
import org.jetbrains.exposed.v1.core.*
import org.jetbrains.exposed.v1.jdbc.*
import org.springframework.stereotype.Repository
import java.time.OffsetDateTime
import java.util.UUID

/**
 * `ticket_templates` and its categories, in one repository because neither is readable
 * without the other — the shape `CustomFieldRepository` already has for its two tables.
 *
 * Categories are read in a second query and never as a join onto the templates, which would
 * return one row per category and make the caller de-duplicate a template it already has.
 * Two queries for a whole list, the same arithmetic `CustomFieldService.list` makes for its
 * value counts.
 */
@Repository
class TicketTemplateRepository(private val codec: TemplateBodyCodec) {

	fun findById(id: UUID): TicketTemplate? =
		TicketTemplates.selectAll().where { TicketTemplates.id eq id }
			.singleOrNull()
			?.let { it.toTemplate(categoriesFor(listOf(it[TicketTemplates.id]))) }

	/**
	 * Everything a composer in [teamId] may offer: the instance catalogue plus that team's
	 * own. A null [teamId] is a draft, or the settings screen editing the shipped
	 * catalogue, and gets the instance level alone.
	 *
	 * Ordered by level then name, so the picker's two groups arrive already grouped and the
	 * client sorts nothing. `teamId IS NULL` first because Kanso's are the ones a fresh
	 * instance has.
	 */
	fun available(teamId: UUID?): List<TicketTemplate> {
		val rows = TicketTemplates.selectAll()
			.where {
				if (teamId == null) TicketTemplates.teamId.isNull()
				else TicketTemplates.teamId.isNull() or (TicketTemplates.teamId eq teamId)
			}
			.orderBy(TicketTemplates.teamId to SortOrder.ASC_NULLS_FIRST)
			.orderBy(TicketTemplates.name to SortOrder.ASC)
			.toList()
		val categories = categoriesFor(rows.map { it[TicketTemplates.id] })
		return rows.map { it.toTemplate(categories) }
	}

	/** Exactly the comparison the two partial indexes make, so a pre-check cannot miss. */
	fun findByName(teamId: UUID?, name: String): TicketTemplate? =
		TicketTemplates.selectAll()
			.where {
				val sameName = TicketTemplates.name eq name
				if (teamId == null) sameName and TicketTemplates.teamId.isNull()
				else sameName and (TicketTemplates.teamId eq teamId)
			}
			.singleOrNull()
			?.let { it.toTemplate(categoriesFor(listOf(it[TicketTemplates.id]))) }

	fun insert(template: TicketTemplate): TicketTemplate {
		TicketTemplates.insert {
			it[TicketTemplates.id] = template.id
			it[TicketTemplates.teamId] = template.teamId
			it[TicketTemplates.name] = template.name
			it[TicketTemplates.summary] = template.summary
			it[TicketTemplates.body] = codec.encode(template.body)
			it[TicketTemplates.createdAt] = template.createdAt
			it[TicketTemplates.updatedAt] = template.updatedAt
		}
		writeCategories(template.id, template.categories)
		return template.copy(categories = template.categories.distinct())
	}

	/**
	 * Categories are deleted and re-inserted rather than diffed, which is the same ruling
	 * `TicketService.setAssignees` makes about a set that arrives whole: a diff is three
	 * statements and a correctness argument where this is two statements and none.
	 */
	fun update(
		id: UUID,
		name: String,
		summary: String?,
		body: TemplateBody,
		categories: List<String>,
	): TicketTemplate {
		TicketTemplates.update({ TicketTemplates.id eq id }) {
			it[TicketTemplates.name] = name
			it[TicketTemplates.summary] = summary
			it[TicketTemplates.body] = codec.encode(body)
			it[TicketTemplates.updatedAt] = OffsetDateTime.now()
		}
		TicketTemplateCategories.deleteWhere { templateId eq id }
		writeCategories(id, categories)
		return findById(id) ?: error("Template $id vanished inside its own update")
	}

	fun delete(id: UUID) {
		// The categories go with it through `ON DELETE CASCADE`, which is why there is no
		// second statement here — and why removing that cascade would silently orphan rows.
		TicketTemplates.deleteWhere { TicketTemplates.id eq id }
	}

	private fun writeCategories(templateId: UUID, categories: List<String>) {
		val clean = categories.map { it.trim() }.filter { it.isNotEmpty() }.distinct()
		clean.forEach { category ->
			TicketTemplateCategories.insert {
				it[TicketTemplateCategories.templateId] = templateId
				it[TicketTemplateCategories.name] = category
			}
		}
	}

	private fun categoriesFor(ids: List<UUID>): Map<UUID, List<String>> {
		if (ids.isEmpty()) return emptyMap()
		return TicketTemplateCategories.selectAll()
			.where { TicketTemplateCategories.templateId inList ids }
			.orderBy(TicketTemplateCategories.name to SortOrder.ASC)
			.groupBy({ it[TicketTemplateCategories.templateId] }, { it[TicketTemplateCategories.name] })
	}

	private fun ResultRow.toTemplate(categories: Map<UUID, List<String>>) = TicketTemplate(
		id = this[TicketTemplates.id],
		teamId = this[TicketTemplates.teamId],
		name = this[TicketTemplates.name],
		summary = this[TicketTemplates.summary],
		body = codec.decode(this[TicketTemplates.body]),
		categories = categories[this[TicketTemplates.id]] ?: emptyList(),
		createdAt = this[TicketTemplates.createdAt],
		updatedAt = this[TicketTemplates.updatedAt],
	)
}
```

- [ ] **Step 4: Run the tests to watch them pass**

```bash
cd apps/api && ./gradlew test --tests 'dev.kanso.repo.TicketTemplateSchemaTest'
```

Expected: PASS, four tests.

- [ ] **Step 5: Commit**

```bash
git add apps/api/src/main/kotlin/dev/kanso/repo/TicketTemplateRepository.kt \
        apps/api/src/test/kotlin/dev/kanso/repo/TicketTemplateSchemaTest.kt
git commit -m "feat(api): templates in, templates out, categories in a second query

A join would return one row per category and make the caller de-duplicate a
template it already has. Categories are replaced wholesale on update, the
ruling setAssignees already makes about a set that arrives whole.

Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>"
```

---

## Task 4: Resolution — names become rows, and what does not is said out loud

**Files:**
- Create: `apps/api/src/main/kotlin/dev/kanso/service/TemplateResolver.kt`
- Test: `apps/api/src/test/kotlin/dev/kanso/service/TemplateResolverTest.kt`

**Interfaces:**
- Consumes: `TicketTemplate`, `TemplateBody` (Task 2); `LabelRepository`,
  `CustomFieldRepository`, `FieldValueCodec` (existing).
- Produces:
  - `data class Unresolved(labels: List<String>, fields: List<String>)`
  - `data class ResolvedTemplate(title: String?, description: String?, priority: TicketPriority?, estimate: Int?, labelIds: List<UUID>, fieldValues: Map<UUID, String>, unresolved: Unresolved)`
  - `TemplateResolver.resolve(template: TicketTemplate, teamId: UUID?): ResolvedTemplate`

**Before writing:** read `apps/api/src/main/kotlin/dev/kanso/service/FieldValueCodec.kt` and
`apps/api/src/main/kotlin/dev/kanso/repo/LabelRepository.kt` to get the exact signatures for
validating a field value against its definition and for listing a team's labels. This task's
code below calls `fields.forTeam(teamId)` and `labels.forTeam(teamId)`; if either differs,
follow the repository rather than this plan.

- [ ] **Step 1: Write the failing test**

Create `apps/api/src/test/kotlin/dev/kanso/service/TemplateResolverTest.kt`:

```kotlin
package dev.kanso.service

import dev.kanso.PostgresTest
import dev.kanso.auth.hash
import dev.kanso.domain.InstanceRole
import dev.kanso.domain.MemberRole
import dev.kanso.domain.TemplateBody
import dev.kanso.domain.Team
import dev.kanso.domain.TicketTemplate
import dev.kanso.domain.User
import dev.kanso.repo.TeamRepository
import dev.kanso.repo.UserRepository
import org.springframework.beans.factory.annotation.Autowired
import org.springframework.security.crypto.password.PasswordEncoder
import org.springframework.transaction.annotation.Transactional
import java.time.OffsetDateTime
import java.util.UUID
import kotlin.test.Test
import kotlin.test.assertEquals
import kotlin.test.assertTrue

/**
 * Where a name becomes a row, and where it fails to.
 *
 * The failures are the point of this file. A resolver that quietly dropped what it could not
 * match would make a template that half-works indistinguishable from one that works, and the
 * composer would have nothing to print.
 */
@Transactional
class TemplateResolverTest : PostgresTest() {

	@Autowired lateinit var resolver: TemplateResolver
	@Autowired lateinit var labels: LabelService
	@Autowired lateinit var fields: CustomFieldService
	@Autowired lateinit var teams: TeamService
	@Autowired lateinit var teamRepo: TeamRepository
	@Autowired lateinit var users: UserRepository
	@Autowired lateinit var encoder: PasswordEncoder

	private val admin: User by lazy {
		users.createLocalUser(
			email = "resolver-${UUID.randomUUID()}@kanso.test",
			displayName = "Resolver",
			passwordHash = encoder.hash("correct-horse-battery"),
			role = InstanceRole.ADMIN,
		)
	}

	private fun team(): Team =
		teams.create(admin, "Resolve", "R${UUID.randomUUID().toString().take(4).uppercase()}", null)
			.also { teamRepo.addMember(it.id, admin.id, MemberRole.MEMBER) }

	private fun template(body: TemplateBody) = TicketTemplate(
		id = UUID.randomUUID(), teamId = null, name = "T${UUID.randomUUID()}",
		summary = null, body = body, categories = emptyList(),
		createdAt = OffsetDateTime.now(), updatedAt = OffsetDateTime.now(),
	)

	@Test
	fun `a label that exists resolves to its id`() {
		val team = team()
		val bug = labels.create(admin, team.id, "bug", "rose")

		val resolved = resolver.resolve(template(TemplateBody(labels = listOf("bug"))), team.id)

		assertEquals(listOf(bug.id), resolved.labelIds)
		assertEquals(emptyList(), resolved.unresolved.labels)
	}

	@Test
	fun `case does not decide whether a label resolves`() {
		val team = team()
		val bug = labels.create(admin, team.id, "Bug", "rose")

		val resolved = resolver.resolve(template(TemplateBody(labels = listOf("bug"))), team.id)

		assertEquals(listOf(bug.id), resolved.labelIds)
	}

	@Test
	fun `a label the team does not have is reported, not dropped`() {
		val team = team()

		val resolved = resolver.resolve(template(TemplateBody(labels = listOf("regression"))), team.id)

		assertEquals(emptyList(), resolved.labelIds)
		assertEquals(listOf("regression"), resolved.unresolved.labels)
	}

	@Test
	fun `a value that does not fit its field's type is reported under the field's name`() {
		val team = team()
		fields.define(admin, team.id, "Weight", "number", false, emptyList())

		val resolved = resolver.resolve(
			template(TemplateBody(fields = mapOf("Weight" to "heavy"))),
			team.id,
		)

		assertEquals(emptyMap(), resolved.fieldValues)
		assertEquals(listOf("Weight"), resolved.unresolved.fields)
	}

	@Test
	fun `a draft resolves the scalars and reports everything else`() {
		val body = TemplateBody(
			title = "[Bug] ",
			description = "## What happens\n",
			labels = listOf("bug"),
			fields = mapOf("Severity" to "major"),
		)

		val resolved = resolver.resolve(template(body), teamId = null)

		assertEquals("[Bug] ", resolved.title)
		assertEquals("## What happens\n", resolved.description)
		assertTrue(resolved.labelIds.isEmpty())
		assertEquals(listOf("bug"), resolved.unresolved.labels)
		assertEquals(listOf("Severity"), resolved.unresolved.fields)
	}
}
```

- [ ] **Step 2: Run it to watch it fail**

```bash
cd apps/api && ./gradlew test --tests 'dev.kanso.service.TemplateResolverTest'
```

Expected: FAIL — `TemplateResolver` is unresolved.

- [ ] **Step 3: Write the resolver**

Create `apps/api/src/main/kotlin/dev/kanso/service/TemplateResolver.kt`:

```kotlin
package dev.kanso.service

import dev.kanso.domain.TemplateBody
import dev.kanso.domain.TicketPriority
import dev.kanso.domain.TicketTemplate
import dev.kanso.repo.CustomFieldRepository
import dev.kanso.repo.LabelRepository
import org.springframework.stereotype.Service
import org.springframework.transaction.annotation.Transactional
import java.util.UUID

/**
 * What a template asked for and this team cannot give.
 *
 * Carried out with the answer rather than logged and forgotten, the way `unestimated`
 * travels with every points total in this package. The composer prints it — "this template
 * also sets the label `regression`, which this team does not have" — and that sentence is
 * the whole difference between a template that degrades honestly and one that silently does
 * less than it claims.
 *
 * Names, not ids, because there is no id: these are precisely the ones that matched nothing.
 */
data class Unresolved(
	val labels: List<String> = emptyList(),
	val fields: List<String> = emptyList(),
) {
	val any: Boolean get() = labels.isNotEmpty() || fields.isNotEmpty()
}

/** A template read against one team: ids where there were names, and what stayed a name. */
data class ResolvedTemplate(
	val title: String?,
	val description: String?,
	val priority: TicketPriority?,
	val estimate: Int?,
	val labelIds: List<UUID>,
	val fieldValues: Map<UUID, String>,
	val unresolved: Unresolved,
)

/**
 * The one place a template's names become a team's rows.
 *
 * **On the server rather than in the composer, and that is the load-bearing choice in this
 * feature.** Chantier A extends the MCP over the whole product, and an agent creating a
 * ticket from a template needs this same rule. Written in TypeScript in the browser it
 * would have to be written a second time in Kotlin for the agent, and the two would disagree
 * within a release — probably about case, probably about what happens to a field whose type
 * changed under a template that names it.
 *
 * Resolution at the point of use is not a new pattern being smuggled in. `TriageService`
 * already takes a `StatusCategory` and asks a team's catalogue which of its own words means
 * that; this asks a team's catalogue which of its own labels is called `bug`.
 *
 * A null team resolves nothing and reports everything, which is `V35`'s ruling about drafts
 * carried forward: a ticket nobody has filed is not yet part of any team's agreement about
 * how work is described.
 */
@Service
class TemplateResolver(
	private val labels: LabelRepository,
	private val fields: CustomFieldRepository,
	private val values: FieldValueCodec,
) {

	@Transactional(readOnly = true)
	fun resolve(template: TicketTemplate, teamId: UUID?): ResolvedTemplate {
		val body = template.body
		if (teamId == null) {
			return ResolvedTemplate(
				title = body.title,
				description = body.description,
				priority = body.priority,
				estimate = body.estimate,
				labelIds = emptyList(),
				fieldValues = emptyMap(),
				unresolved = Unresolved(body.labels, body.fields.keys.toList()),
			)
		}

		val (labelIds, missingLabels) = resolveLabels(body, teamId)
		val (fieldValues, missingFields) = resolveFields(body, teamId)

		return ResolvedTemplate(
			title = body.title,
			description = body.description,
			priority = body.priority,
			estimate = body.estimate,
			labelIds = labelIds,
			fieldValues = fieldValues,
			unresolved = Unresolved(missingLabels, missingFields),
		)
	}

	/**
	 * Case-insensitively, because a team that wrote `Bug` and a template that says `bug`
	 * mean the same word and a reader told otherwise would conclude the feature is broken.
	 * The codec already lower-cased the template's side, so only the team's needs folding.
	 */
	private fun resolveLabels(body: TemplateBody, teamId: UUID): Pair<List<UUID>, List<String>> {
		if (body.labels.isEmpty()) return emptyList<UUID>() to emptyList()
		val byName = labels.forTeam(teamId).associateBy { it.name.lowercase() }
		val found = mutableListOf<UUID>()
		val missing = mutableListOf<String>()
		body.labels.forEach { name ->
			byName[name]?.let { found += it.id } ?: run { missing += name }
		}
		return found to missing
	}

	/**
	 * A field resolves only if the team defines it **and** the template's value is one that
	 * definition can hold. Both failures land in the same list under the field's name, which
	 * is the honest reading: from the composer's side "this team has no Severity" and "this
	 * team's Severity cannot be `major`" are the same sentence — the value is not going to
	 * appear — and splitting them would put a distinction on screen that helps nobody
	 * standing in front of a form.
	 */
	private fun resolveFields(
		body: TemplateBody,
		teamId: UUID,
	): Pair<Map<UUID, String>, List<String>> {
		if (body.fields.isEmpty()) return emptyMap<UUID, String>() to emptyList()
		val byName = fields.forTeam(teamId).associateBy { it.name.lowercase() }
		val found = mutableMapOf<UUID, String>()
		val missing = mutableListOf<String>()
		body.fields.forEach { (name, value) ->
			val definition = byName[name.lowercase()]
			if (definition == null) {
				missing += name
				return@forEach
			}
			// The definition's own validator, not a second copy of it: a `select` whose
			// options changed and a `number` given a word have to fail the same way here as
			// they would on the ticket itself.
			runCatching { values.validate(definition, value) }
				.onSuccess { found[definition.id] = value }
				.onFailure { missing += name }
		}
		return found to missing
	}
}
```

- [ ] **Step 4: Run the test to watch it pass**

```bash
cd apps/api && ./gradlew test --tests 'dev.kanso.service.TemplateResolverTest'
```

Expected: PASS, five tests. If `FieldValueCodec` exposes no `validate(definition, value)`,
use whatever it does expose — the rule is *the definition's own validator, never a second
copy* — and update this task's code to match.

- [ ] **Step 5: Commit**

```bash
git add apps/api/src/main/kotlin/dev/kanso/service/TemplateResolver.kt \
        apps/api/src/test/kotlin/dev/kanso/service/TemplateResolverTest.kt
git commit -m "feat(api): a template's names become a team's rows, on the server

On the server because chantier A's MCP needs the same rule, and a second copy
in TypeScript would disagree with this one within a release.

What does not resolve travels out with the answer instead of being dropped, so
the composer can say so. A null team resolves nothing, which is V35's ruling
about drafts carried forward.

Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>"
```

---

## Task 5: The service and its two-level guard

**Files:**
- Create: `apps/api/src/main/kotlin/dev/kanso/service/TicketTemplateService.kt`
- Test: `apps/api/src/test/kotlin/dev/kanso/service/TicketTemplateTest.kt`

**Interfaces:**
- Consumes: `TicketTemplateRepository` (Task 3), `TemplateResolver` (Task 4), `TicketAccess`,
  `TeamRepository` (existing).
- Produces:
  - `list(teamId: UUID?): List<TicketTemplate>`
  - `get(id: UUID): TicketTemplate`
  - `resolved(id: UUID, teamId: UUID?): ResolvedTemplate`
  - `create(actor: User, teamId: UUID?, name: String, summary: String?, body: TemplateBody, categories: List<String>): TicketTemplate`
  - `update(actor: User, id: UUID, name: String, summary: String?, body: TemplateBody, categories: List<String>): TicketTemplate`
  - `delete(actor: User, id: UUID)`

- [ ] **Step 1: Write the failing test**

Create `apps/api/src/test/kotlin/dev/kanso/service/TicketTemplateTest.kt`:

```kotlin
package dev.kanso.service

import dev.kanso.PostgresTest
import dev.kanso.auth.hash
import dev.kanso.domain.InstanceRole
import dev.kanso.domain.MemberRole
import dev.kanso.domain.TemplateBody
import dev.kanso.domain.Team
import dev.kanso.domain.User
import dev.kanso.repo.TeamRepository
import dev.kanso.repo.UserRepository
import org.springframework.beans.factory.annotation.Autowired
import org.springframework.security.access.AccessDeniedException
import org.springframework.security.crypto.password.PasswordEncoder
import org.springframework.transaction.annotation.Transactional
import java.util.UUID
import kotlin.test.Test
import kotlin.test.assertEquals
import kotlin.test.assertFailsWith
import kotlin.test.assertTrue

/**
 * The two levels, and who may write at each.
 *
 * The guard is not new code and these tests are here to prove it: `requireTeam` already lets
 * an instance admin through and already refuses a viewer before it asks about membership, so
 * what is being asserted is that this service reached for the existing boundary rather than
 * inventing a parallel one.
 */
@Transactional
class TicketTemplateTest : PostgresTest() {

	@Autowired lateinit var templates: TicketTemplateService
	@Autowired lateinit var teams: TeamService
	@Autowired lateinit var teamRepo: TeamRepository
	@Autowired lateinit var users: UserRepository
	@Autowired lateinit var encoder: PasswordEncoder

	private fun user(role: InstanceRole) = users.createLocalUser(
		email = "tpl-${UUID.randomUUID()}@kanso.test",
		displayName = "Template ${role.wire}",
		passwordHash = encoder.hash("correct-horse-battery"),
		role = role,
	)

	private val admin: User by lazy { user(InstanceRole.ADMIN) }

	private fun team(owner: User = admin): Team =
		teams.create(admin, "Templates", "T${UUID.randomUUID().toString().take(4).uppercase()}", null)
			.also { teamRepo.addMember(it.id, owner.id, MemberRole.MEMBER) }

	private fun body() = TemplateBody(description = "## What happens\n")

	@Test
	fun `an instance admin may write at instance level`() {
		val made = templates.create(admin, null, "Spike", null, body(), listOf("Engineering"))
		assertEquals(null, made.teamId)
		assertEquals(listOf("Engineering"), made.categories)
	}

	@Test
	fun `a member may not write at instance level`() {
		val member = user(InstanceRole.MEMBER)
		team(member)
		assertFailsWith<AccessDeniedException> {
			templates.create(member, null, "Sneaky", null, body(), emptyList())
		}
	}

	@Test
	fun `a member may write in their own team`() {
		val member = user(InstanceRole.MEMBER)
		val team = team(member)
		val made = templates.create(member, team.id, "Support", null, body(), emptyList())
		assertEquals(team.id, made.teamId)
	}

	@Test
	fun `a member may not write in a team that is not theirs`() {
		val member = user(InstanceRole.MEMBER)
		team(member)
		val other = team(admin)
		assertFailsWith<AccessDeniedException> {
			templates.create(member, other.id, "Trespass", null, body(), emptyList())
		}
	}

	@Test
	fun `a viewer is refused at both levels`() {
		val viewer = user(InstanceRole.VIEWER)
		val team = team(viewer)
		assertFailsWith<AccessDeniedException> {
			templates.create(viewer, null, "Read only", null, body(), emptyList())
		}
		assertFailsWith<AccessDeniedException> {
			templates.create(viewer, team.id, "Read only", null, body(), emptyList())
		}
	}

	@Test
	fun `a name may repeat across levels but not inside one`() {
		val team = team()
		templates.create(admin, null, "Bugfix", null, body(), emptyList())
		// The same word one level down is a team deliberately writing its own.
		templates.create(admin, team.id, "Bugfix", null, body(), emptyList())

		assertFailsWith<ConflictException> {
			templates.create(admin, team.id, "Bugfix", null, body(), emptyList())
		}
	}

	@Test
	fun `a team sees the instance catalogue and its own, and not another team's`() {
		val mine = team()
		val theirs = team()
		templates.create(admin, mine.id, "Mine", null, body(), emptyList())
		templates.create(admin, theirs.id, "Theirs", null, body(), emptyList())

		val names = templates.list(mine.id).map { it.name }
		assertTrue(names.contains("Bug"), "the shipped catalogue is always offered")
		assertTrue(names.contains("Mine"))
		assertTrue(!names.contains("Theirs"))
	}

	@Test
	fun `reading is open to anybody who is not writing`() {
		val viewer = user(InstanceRole.VIEWER)
		val team = team(viewer)
		// No actor argument at all: a template's name is a word a screen prints, like a
		// label or a status, and a reader who could not have it would see an empty picker.
		assertTrue(templates.list(team.id).isNotEmpty())
	}
}
```

- [ ] **Step 2: Run it to watch it fail**

```bash
cd apps/api && ./gradlew test --tests 'dev.kanso.service.TicketTemplateTest'
```

Expected: FAIL — `TicketTemplateService` is unresolved.

- [ ] **Step 3: Write the service**

Create `apps/api/src/main/kotlin/dev/kanso/service/TicketTemplateService.kt`:

```kotlin
package dev.kanso.service

import dev.kanso.domain.TemplateBody
import dev.kanso.domain.TicketTemplate
import dev.kanso.domain.User
import dev.kanso.repo.TeamRepository
import dev.kanso.repo.TicketTemplateRepository
import org.springframework.security.access.AccessDeniedException
import org.springframework.stereotype.Service
import org.springframework.transaction.annotation.Transactional
import java.time.OffsetDateTime
import java.util.UUID

/**
 * The catalogue, at two levels, and who may change each.
 *
 * **The guard splits on the level and reuses what already exists.** A team template goes
 * through [TicketAccess.requireTeam], the same boundary `LabelService.create` and
 * `CustomFieldService.define` use. An instance template requires
 * `InstanceRole.canConfigureInstance`, which is the only new sentence in this file.
 *
 * Both refuse a viewer before either check — `requireTeam` asks `requireSeatThatWrites`
 * first, and [requireConfigurator] asks `mayWrite` first — so the read-only seat is enforced
 * here without this file naming it, including for a viewer's agent, since every writing tool
 * reaches a service that reaches here.
 *
 * Reading takes no actor at all. A template's name is a word a screen prints, like a label
 * or a status, and `docs/architecture.md`'s rule is that reads are open and writes are
 * scoped.
 */
@Service
class TicketTemplateService(
	private val templates: TicketTemplateRepository,
	private val teams: TeamRepository,
	private val access: TicketAccess,
	private val resolver: TemplateResolver,
) {

	@Transactional(readOnly = true)
	fun list(teamId: UUID?): List<TicketTemplate> = templates.available(teamId)

	@Transactional(readOnly = true)
	fun get(id: UUID): TicketTemplate =
		templates.findById(id) ?: throw NotFoundException("No template $id")

	/**
	 * A template read against the team the composer is currently pointed at, which is not
	 * necessarily the template's own — that is the whole point of an instance template.
	 */
	@Transactional(readOnly = true)
	fun resolved(id: UUID, teamId: UUID?): ResolvedTemplate = resolver.resolve(get(id), teamId)

	@Transactional
	fun create(
		actor: User,
		teamId: UUID?,
		name: String,
		summary: String?,
		body: TemplateBody,
		categories: List<String>,
	): TicketTemplate {
		// First, as every write in this package does, and before the name is even looked at.
		requireLevel(actor, teamId)
		teamId?.let { if (teams.findById(it) == null) throw BadRequestException("No team $it") }

		val trimmed = requireName(name)
		// Pre-checked rather than left to the partial index, so a second `Bug` is the 409 it
		// is instead of a 500 from the driver. The index is still the backstop, and it is the
		// only thing that holds under a concurrent create.
		if (templates.findByName(teamId, trimmed) != null) {
			throw ConflictException(
				if (teamId == null) "Kanso already ships a template called $trimmed"
				else "${teams.findById(teamId)?.name ?: "That team"} already has a template called $trimmed",
			)
		}

		val now = OffsetDateTime.now()
		return templates.insert(
			TicketTemplate(
				id = UUID.randomUUID(),
				teamId = teamId,
				name = trimmed,
				summary = summary?.trim()?.ifEmpty { null },
				body = body,
				categories = categories,
				createdAt = now,
				updatedAt = now,
			),
		)
	}

	/**
	 * A template does not change level. Moving one from the instance into a team, or the
	 * other way, is a different object with a different audience and a different guard, and
	 * expressing it as an edit would mean one request that has to pass *both* checks and a
	 * name that has to be free on *both* sides. Delete and re-create says the same thing in
	 * two gestures that are each obviously safe.
	 */
	@Transactional
	fun update(
		actor: User,
		id: UUID,
		name: String,
		summary: String?,
		body: TemplateBody,
		categories: List<String>,
	): TicketTemplate {
		val existing = get(id)
		requireLevel(actor, existing.teamId)

		val trimmed = requireName(name)
		if (trimmed != existing.name) {
			templates.findByName(existing.teamId, trimmed)?.let {
				throw ConflictException("There is already a template called $trimmed at that level")
			}
		}
		return templates.update(id, trimmed, summary?.trim()?.ifEmpty { null }, body, categories)
	}

	@Transactional
	fun delete(actor: User, id: UUID) {
		val existing = get(id)
		requireLevel(actor, existing.teamId)
		// Nothing points at a template — no ticket remembers being made from one, by design —
		// so there is no count to print and nothing to cascade but its own categories.
		templates.delete(id)
	}

	/**
	 * The one new rule in this feature, and it is one line.
	 *
	 * A null team means the instance catalogue, which belongs to whoever configures the
	 * instance. Everything else is the team boundary this product already has.
	 */
	private fun requireLevel(actor: User, teamId: UUID?) {
		if (teamId == null) requireConfigurator(actor) else access.requireTeam(actor, teamId)
	}

	private fun requireConfigurator(actor: User) {
		// The seat first and said differently, following `TicketAccess.requireSeatThatWrites`:
		// telling a viewer they are not an admin invites them to ask to become one, which
		// would change nothing.
		if (!actor.instanceRole.mayWrite) throw AccessDeniedException(TicketAccess.READS_NOT_WRITES)
		if (!actor.instanceRole.canConfigureInstance) {
			throw AccessDeniedException("Kanso's own templates are an instance administrator's")
		}
	}

	private fun requireName(name: String): String =
		name.trim().ifEmpty { throw BadRequestException("A template needs a name") }
			.also {
				if (it.length > 80) {
					throw BadRequestException("A template name is at most 80 characters")
				}
			}
}
```

If `TicketAccess.READS_NOT_WRITES` is private, make it `internal` in a separate one-line
commit with a comment saying why, or copy its sentence — do not invent a second wording.

- [ ] **Step 4: Run the test to watch it pass**

```bash
cd apps/api && ./gradlew test --tests 'dev.kanso.service.TicketTemplateTest'
```

Expected: PASS, eight tests.

- [ ] **Step 5: Commit**

```bash
git add apps/api/src/main/kotlin/dev/kanso/service/TicketTemplateService.kt \
        apps/api/src/test/kotlin/dev/kanso/service/TicketTemplateTest.kt
git commit -m "feat(api): the catalogue, and the one new access rule it needs

A team template reuses requireTeam. An instance template requires
canConfigureInstance, which is the only sentence in this feature that did not
already exist. A viewer is refused at both levels before either check.

A template does not change level: that would be one request passing two guards
with a name that has to be free on both sides. Delete and re-create instead.

Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>"
```

---

## Task 6: The routes

**Files:**
- Create: `apps/api/src/main/kotlin/dev/kanso/api/TicketTemplateController.kt`
- Test: `apps/api/src/test/kotlin/dev/kanso/auth/TicketTemplateSeatTest.kt`

**Interfaces:**
- Consumes: `TicketTemplateService` (Task 5), `TemplateBodyCodec` (Task 2), `CurrentUser`.
- Produces: the six routes listed in the spec, and `TemplateResponse` / `ResolvedResponse` /
  `TemplateRequest` DTOs.

**Before writing:** read `apps/api/src/test/kotlin/dev/kanso/auth/CustomFieldSeatTest.kt`
and copy its shape exactly — it is the file this one is a sibling of, and it already knows
how to drive MockMvc as a viewer.

- [ ] **Step 1: Write the failing seat test**

Create `apps/api/src/test/kotlin/dev/kanso/auth/TicketTemplateSeatTest.kt`, modelled on
`CustomFieldSeatTest`, asserting:

```kotlin
	@Test
	fun `a viewer may read the catalogue and may not write to it`() {
		// GET  /api/tickets/templates            -> 200
		// POST /api/tickets/templates            -> 403
		// PUT  /api/tickets/templates/{id}       -> 403
		// DELETE /api/tickets/templates/{id}     -> 403
	}
```

Fill the body following `CustomFieldSeatTest`'s existing MockMvc helpers rather than
inventing new ones. **`ReadOnlySeat` is not edited**: it is an allow-list of the writes a
reader may still make, deny is the default, and these three writes are refused by a file
this feature never mentions. A test that passes *because* the endpoint does not exist yet is
not a passing test — assert the `200` on the read first so the file fails for the right
reason.

- [ ] **Step 2: Run it to watch it fail**

```bash
cd apps/api && ./gradlew test --tests 'dev.kanso.auth.TicketTemplateSeatTest'
```

Expected: FAIL — 404 on the read, because no controller answers yet.

- [ ] **Step 3: Write the controller**

Create `apps/api/src/main/kotlin/dev/kanso/api/TicketTemplateController.kt`:

```kotlin
package dev.kanso.api

import dev.kanso.auth.CurrentUser
import dev.kanso.domain.TemplateBody
import dev.kanso.domain.TicketTemplate
import dev.kanso.service.ResolvedTemplate
import dev.kanso.service.TemplateBodyCodec
import dev.kanso.service.TicketTemplateService
import jakarta.validation.Valid
import jakarta.validation.constraints.NotBlank
import org.springframework.http.HttpStatus
import org.springframework.web.bind.annotation.*
import java.util.UUID

/**
 * The body arrives as the same document it is stored as, and goes through
 * [TemplateBodyCodec] on the way in — so a malformed template is refused with the
 * vocabulary named, at the edge, rather than by a driver error at the insert.
 */
data class TemplateRequest(
	/** Null is the instance level. Only present on create; an update never moves a level. */
	val teamId: UUID? = null,
	@field:NotBlank val name: String,
	val summary: String? = null,
	val body: Map<String, Any?> = emptyMap(),
	val categories: List<String> = emptyList(),
)

data class TemplateResponse(
	val id: UUID,
	/** Null means Kanso ships it. The picker's two groups are drawn off this and nothing else. */
	val teamId: UUID?,
	val name: String,
	val summary: String?,
	val body: Map<String, Any?>,
	val categories: List<String>,
)

data class UnresolvedResponse(val labels: List<String>, val fields: List<String>)

data class ResolvedResponse(
	val title: String?,
	val description: String?,
	val priority: String?,
	val estimate: Int?,
	val labelIds: List<UUID>,
	/** Field id to value, ready for `PUT /api/tickets/{id}/fields`. */
	val fieldValues: Map<UUID, String>,
	val unresolved: UnresolvedResponse,
)

/**
 * Under `/api/tickets/templates` rather than `/api/templates`, because `templates` alone is
 * a word `doc_templates` already has a claim on — `/api/docs/templates` is live — and a
 * bare `/api/templates` would be the third thing in this product called a template with
 * nothing in the path to say which.
 *
 * **Nothing here goes in `ReadOnlySeat`.** That list is an allow-list of the writes a reader
 * may still make; deny is the default, so the three writes below are refused to a viewer by
 * a file this one never mentions.
 *
 * Nothing here needs a `docker/Caddyfile` entry either: every route is under `/api`, which
 * the routing table already covers wholesale, so `CaddyRoutingTableTest` stays green.
 */
@RestController
@RequestMapping("/api/tickets/templates")
class TicketTemplateController(
	private val templates: TicketTemplateService,
	private val codec: TemplateBodyCodec,
	private val currentUser: CurrentUser,
) {

	/**
	 * Without a `teamId` this is the instance catalogue alone, which is what the settings
	 * screen asks for when an admin is editing the shipped templates rather than filing a
	 * ticket. With one it is that catalogue plus the team's own.
	 */
	@GetMapping
	fun list(@RequestParam(required = false) teamId: UUID?): List<TemplateResponse> =
		templates.list(teamId).map { it.toResponse() }

	@GetMapping("/{id}")
	fun get(@PathVariable id: UUID): TemplateResponse = templates.get(id).toResponse()

	@GetMapping("/{id}/resolved")
	fun resolved(
		@PathVariable id: UUID,
		@RequestParam(required = false) teamId: UUID?,
	): ResolvedResponse = templates.resolved(id, teamId).toResponse()

	@PostMapping
	@ResponseStatus(HttpStatus.CREATED)
	fun create(@Valid @RequestBody request: TemplateRequest): TemplateResponse =
		templates.create(
			actor = currentUser.require(),
			teamId = request.teamId,
			name = request.name,
			summary = request.summary,
			body = request.decodedBody(),
			categories = request.categories,
		).toResponse()

	/**
	 * [TemplateRequest.teamId] is ignored here rather than refused, unlike a custom field's
	 * type. A client sending back the object it read is the ordinary case and the level it
	 * carries is the level the row already has; the one gesture that would *change* it does
	 * not exist — see `TicketTemplateService.update`.
	 */
	@PutMapping("/{id}")
	fun update(
		@PathVariable id: UUID,
		@Valid @RequestBody request: TemplateRequest,
	): TemplateResponse =
		templates.update(
			actor = currentUser.require(),
			id = id,
			name = request.name,
			summary = request.summary,
			body = request.decodedBody(),
			categories = request.categories,
		).toResponse()

	@DeleteMapping("/{id}")
	@ResponseStatus(HttpStatus.NO_CONTENT)
	fun delete(@PathVariable id: UUID) = templates.delete(currentUser.require(), id)

	private fun TemplateRequest.decodedBody(): TemplateBody =
		codec.decode(codec.encodeRaw(body))

	private fun TicketTemplate.toResponse() = TemplateResponse(
		id = id,
		teamId = teamId,
		name = name,
		summary = summary,
		body = codec.toMap(body),
		categories = categories,
	)

	private fun ResolvedTemplate.toResponse() = ResolvedResponse(
		title = title,
		description = description,
		priority = priority?.wire,
		estimate = estimate,
		labelIds = labelIds,
		fieldValues = fieldValues,
		unresolved = UnresolvedResponse(unresolved.labels, unresolved.fields),
	)
}
```

- [ ] **Step 4: Add the two codec helpers the controller needs**

In `TemplateBodyCodec`, add:

```kotlin
	/** A request's already-parsed map back to the document `decode` reads. */
	fun encodeRaw(map: Map<String, Any?>): String = json.writeValueAsString(map)

	/** The document a response carries, so a client can send back exactly what it read. */
	@Suppress("UNCHECKED_CAST")
	fun toMap(body: TemplateBody): Map<String, Any?> =
		json.readValue(encode(body), Map::class.java) as Map<String, Any?>
```

- [ ] **Step 5: Run the seat test to watch it pass**

```bash
cd apps/api && ./gradlew test --tests 'dev.kanso.auth.TicketTemplateSeatTest'
```

Expected: PASS.

- [ ] **Step 6: Run the whole API suite**

```bash
cd apps/api && ./gradlew test
```

Expected: PASS. `CaddyRoutingTableTest` in particular — if it fails, a route escaped `/api`
and the fix is the route, not the table.

- [ ] **Step 7: Commit**

```bash
git add apps/api/src/main/kotlin/dev/kanso/api/TicketTemplateController.kt \
        apps/api/src/main/kotlin/dev/kanso/service/TemplateBodyCodec.kt \
        apps/api/src/test/kotlin/dev/kanso/auth/TicketTemplateSeatTest.kt
git commit -m "feat(api): six routes under /api/tickets/templates

Not /api/templates: doc_templates already has a claim on the bare word, and a
third thing called a template with nothing in the path to say which is how a
reader ends up on the wrong one.

ReadOnlySeat is not edited. It is an allow-list; deny is the default, so these
three writes are refused by a file this feature never mentions.

Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>"
```

---

## Task 7: The web client

**Files:**
- Create: `apps/web/src/lib/api/templates.ts`
- Create: `apps/web/src/lib/queries/templates.ts`
- Modify: `apps/web/src/lib/api/core.ts` — `description` joins `createTicket`'s body
- Modify: `apps/web/src/lib/api/index.ts`, `apps/web/src/lib/queries/index.ts`

**Interfaces:**
- Produces: `TicketTemplate`, `TemplateBody`, `ResolvedTemplate`, `templatesApi`,
  `useTemplates`, `useResolveTemplate`, `useCreateTemplate`, `useUpdateTemplate`,
  `useDeleteTemplate`, `templateKeys`.

**Before writing:** read `apps/web/src/lib/api/fields.ts` and
`apps/web/src/lib/queries/fields.ts` and follow them exactly — same doc-comment density,
same `request` helper, same key shape, same invalidation.

- [ ] **Step 1: Add `description` to the create body**

In `apps/web/src/lib/api/core.ts`, inside `createTicket`'s body type, after `title`:

```typescript
    /**
     * Absent rather than empty when the composer is folded, which is every creation that
     * does not start from a template. `TicketService.create` has accepted a description
     * since `V1`; this type simply never offered one, because no screen had a field for it.
     */
    description?: string;
```

- [ ] **Step 2: Write the failing test**

Create `apps/web/src/lib/api/templates.test.ts` asserting the two things worth asserting at
this layer — that `resolveTemplate` puts the team in the query string and omits it for a
draft:

```typescript
import { describe, expect, it, vi, beforeEach } from "vitest";

import { templatesApi } from "./templates";

const fetchMock = vi.fn();

beforeEach(() => {
  fetchMock.mockReset();
  fetchMock.mockResolvedValue({ ok: true, status: 200, json: async () => ({}) });
  vi.stubGlobal("fetch", fetchMock);
});

describe("templatesApi", () => {
  it("names the team it is resolving against", async () => {
    await templatesApi.resolve("abc", "team-1");
    expect(fetchMock.mock.calls[0][0]).toContain(
      "/api/tickets/templates/abc/resolved?teamId=team-1",
    );
  });

  it("omits the team for a draft rather than sending an empty one", async () => {
    await templatesApi.resolve("abc", undefined);
    expect(fetchMock.mock.calls[0][0]).toBe("/api/tickets/templates/abc/resolved");
  });
});
```

- [ ] **Step 3: Run it to watch it fail**

```bash
cd apps/web && pnpm test -- templates
```

Expected: FAIL — module not found. **Node 22 required.**

- [ ] **Step 4: Write the api module**

Create `apps/web/src/lib/api/templates.ts` following `fields.ts`. The types:

```typescript
import { request } from "./core";
import type { EffortPoints, TicketPriority } from "./core";

/**
 * A shape a ticket can start in. `teamId` null means Kanso ships it and every team may use
 * it; set means it is that team's own. The picker draws its two groups off this field and
 * nothing else.
 */
export type TicketTemplate = {
  id: string;
  teamId: string | null;
  name: string;
  summary: string | null;
  body: TemplateBody;
  categories: string[];
};

/**
 * Every key optional, and an absent one means *do not pre-fill this* — which is not the
 * same as an empty string. `title: ""` starts the field blank; an absent `title` leaves the
 * composer's own seeding alone. `TemplateBodyCodec` keeps the two apart on the server and
 * this type must not collapse them, so no key here gets a default.
 */
export type TemplateBody = {
  title?: string;
  description?: string;
  priority?: TicketPriority;
  estimate?: EffortPoints;
  /** Label *names*, lower-cased by the server. Resolved to ids per team, never stored as ids. */
  labels?: string[];
  /** Custom field name to value. Same reason as `labels`. */
  fields?: Record<string, string>;
};

/** What this template means in one particular team, and what it could not mean there. */
export type ResolvedTemplate = {
  title: string | null;
  description: string | null;
  priority: TicketPriority | null;
  estimate: EffortPoints | null;
  labelIds: string[];
  fieldValues: Record<string, string>;
  /**
   * Names that matched nothing in this team. Printed by the composer rather than swallowed:
   * a template that half-works must not be indistinguishable from one that works.
   */
  unresolved: { labels: string[]; fields: string[] };
};

export const templatesApi = {
  list: (teamId?: string) =>
    request<TicketTemplate[]>(
      teamId ? `/api/tickets/templates?teamId=${teamId}` : "/api/tickets/templates",
    ),

  resolve: (id: string, teamId: string | undefined) =>
    request<ResolvedTemplate>(
      teamId
        ? `/api/tickets/templates/${id}/resolved?teamId=${teamId}`
        : `/api/tickets/templates/${id}/resolved`,
    ),

  create: (body: {
    teamId?: string;
    name: string;
    summary?: string;
    body: TemplateBody;
    categories: string[];
  }) =>
    request<TicketTemplate>("/api/tickets/templates", {
      method: "POST",
      body: JSON.stringify(body),
    }),

  update: (
    id: string,
    body: { name: string; summary?: string; body: TemplateBody; categories: string[] },
  ) =>
    request<TicketTemplate>(`/api/tickets/templates/${id}`, {
      method: "PUT",
      body: JSON.stringify(body),
    }),

  remove: (id: string) =>
    request<void>(`/api/tickets/templates/${id}`, { method: "DELETE" }),
};
```

- [ ] **Step 5: Write the queries module**

Create `apps/web/src/lib/queries/templates.ts` following `queries/fields.ts`: a
`templateKeys` object with `list(teamId)` and `resolved(id, teamId)`, a `useTemplates`
query, a `useResolveTemplate` that is a **mutation rather than a query** — resolution is a
gesture, not a subscription, and a query keyed on the pair would cache a team's answer past
the moment the team selector moves — and three mutations invalidating `templateKeys.list`.

- [ ] **Step 6: Re-export and run**

Add `export * from "./templates";` to both `lib/api/index.ts` and `lib/queries/index.ts`,
matching the surrounding lines.

```bash
cd apps/web && pnpm test -- templates && pnpm build
```

Expected: PASS, and a clean build.

- [ ] **Step 7: Commit**

```bash
git add apps/web/src/lib/api/templates.ts apps/web/src/lib/api/templates.test.ts \
        apps/web/src/lib/queries/templates.ts apps/web/src/lib/api/core.ts \
        apps/web/src/lib/api/index.ts apps/web/src/lib/queries/index.ts
git commit -m "feat(web): the template client, and the description the body never carried

TicketService.create has accepted a description since V1 and this type never
offered one, because no screen had a field for it. Task 8 gives it one.

Resolution is a mutation, not a query: a query keyed on (template, team) would
cache an answer past the moment the team selector moves.

Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>"
```

---

## Task 8: The fold — the composer's bookkeeping, pure and alone

This is the task with the real difficulty in it. It is deliberately split from the component
so the rule can be tested without rendering anything.

**Files:**
- Create: `apps/web/src/lib/template-fill.ts`
- Create: `apps/web/src/lib/template-fill.test.ts`

**Interfaces:**
- Consumes: `ResolvedTemplate` (Task 7).
- Produces:
  - `type Filled = { title: string; description: string; priority: TicketPriority; estimate: string; labelIds: string[]; fieldValues: Record<string, string> }`
  - `type Touched = Set<keyof Filled>`
  - `applyTemplate(current: Filled, touched: Touched, resolved: ResolvedTemplate, seed: Filled): Filled`
  - `clearTemplate(current: Filled, touched: Touched, seed: Filled): Filled`

- [ ] **Step 1: Write the failing test**

Create `apps/web/src/lib/template-fill.test.ts`:

```typescript
import { describe, expect, it } from "vitest";

import { applyTemplate, clearTemplate, type Filled } from "./template-fill";

const seed = (): Filled => ({
  title: "",
  description: "",
  priority: "none",
  estimate: "",
  labelIds: [],
  fieldValues: {},
});

const resolved = (over: Partial<Parameters<typeof applyTemplate>[2]> = {}) => ({
  title: "[Bug] ",
  description: "## What happens\n",
  priority: "high" as const,
  estimate: null,
  labelIds: ["label-bug"],
  fieldValues: {},
  unresolved: { labels: [], fields: [] },
  ...over,
});

describe("applyTemplate", () => {
  it("places every field the template names", () => {
    const filled = applyTemplate(seed(), new Set(), resolved(), seed());
    expect(filled.title).toBe("[Bug] ");
    expect(filled.description).toBe("## What happens\n");
    expect(filled.priority).toBe("high");
    expect(filled.labelIds).toEqual(["label-bug"]);
  });

  it("leaves a field the person has edited alone", () => {
    const current = { ...seed(), title: "Login is broken" };
    const filled = applyTemplate(current, new Set(["title"]), resolved(), seed());
    expect(filled.title).toBe("Login is broken");
    // Everything they did not touch still comes from the template.
    expect(filled.description).toBe("## What happens\n");
  });

  it("re-resolving replaces what the template placed, not what the person typed", () => {
    const first = applyTemplate(seed(), new Set(), resolved(), seed());
    const edited = { ...first, description: `${first.description}I clicked login.\n` };
    const touched = new Set<keyof Filled>(["description"]);

    const second = applyTemplate(edited, touched, resolved({ labelIds: ["label-other"] }), seed());

    expect(second.description).toBe("## What happens\nI clicked login.\n");
    expect(second.labelIds).toEqual(["label-other"]);
  });

  it("a key the template does not name falls back to the seed, never to the last template", () => {
    const first = applyTemplate(seed(), new Set(), resolved(), seed());
    const second = applyTemplate(first, new Set(), resolved({ title: null }), seed());
    expect(second.title).toBe("");
  });
});

describe("clearTemplate", () => {
  it("restores the seed for untouched fields and keeps hand edits", () => {
    const filled = applyTemplate(seed(), new Set(), resolved(), seed());
    const edited = { ...filled, title: "Login is broken" };

    const cleared = clearTemplate(edited, new Set(["title"]), seed());

    expect(cleared.title).toBe("Login is broken");
    expect(cleared.description).toBe("");
    expect(cleared.labelIds).toEqual([]);
  });
});
```

- [ ] **Step 2: Run it to watch it fail**

```bash
cd apps/web && pnpm test -- template-fill
```

Expected: FAIL — module not found.

- [ ] **Step 3: Write the rule**

Create `apps/web/src/lib/template-fill.ts`. Pure — no React, no fetch, no clock — for the
reason `PrLinkParser` and `Cascade` are pure on the other side: this is the rule that
decides what happens to something somebody typed, so it has to be assertable as a table
rather than through a rendered component. Its header comment must say *why the `touched` set
exists*: without it, re-resolving after a team change silently discards a sentence somebody
wrote, and that is the one failure in this feature that loses work.

- [ ] **Step 4: Run it to watch it pass**

```bash
cd apps/web && pnpm test -- template-fill
```

Expected: PASS, five tests.

- [ ] **Step 5: Commit**

```bash
git add apps/web/src/lib/template-fill.ts apps/web/src/lib/template-fill.test.ts
git commit -m "feat(web): what the template placed, and what the person typed

Pure, for the reason PrLinkParser is: this decides what happens to something
somebody wrote, so it has to be assertable as a table rather than through a
rendered component.

Without the touched set, re-resolving after a team change silently discards a
sentence somebody typed — the one failure here that loses work.

Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>"
```

---

## Task 9: The composer unfolds

**Files:**
- Create: `apps/web/src/components/template-picker.tsx`
- Modify: `apps/web/src/components/composer.tsx`
- Modify: `apps/web/src/components/ticket-labels.tsx`, `apps/web/src/components/ticket-fields.tsx`
- Test: `apps/web/src/components/composer.test.tsx` (exists — extend it)

**Interfaces:**
- Consumes: `applyTemplate`, `clearTemplate`, `Filled` (Task 8); `useTemplates`,
  `useResolveTemplate` (Task 7).
- Produces: `TemplatePicker` component; `newTicketBody` gains `description`.

- [ ] **Step 1: Write the failing test first — the one that protects the quick path**

Add to `apps/web/src/components/composer.test.tsx`:

```typescript
it("sends exactly today's body when no template is chosen", () => {
  const body = newTicketBody({
    teamId: "team-1",
    title: "Quick thought",
    description: "",
    priority: "none",
    projectId: "",
    assigneeId: "",
    estimate: "",
  });
  // Absent, not empty: a folded composer is indistinguishable on the wire from the one
  // that shipped before templates existed, which is what keeps `c`-then-Enter honest.
  expect("description" in body).toBe(false);
});

it("carries a description once there is one", () => {
  const body = newTicketBody({
    teamId: "team-1",
    title: "[Bug] Login",
    description: "## What happens\n",
    priority: "high",
    projectId: "",
    assigneeId: "",
    estimate: "",
  });
  expect(body.description).toBe("## What happens\n");
});
```

- [ ] **Step 2: Run it to watch it fail**

```bash
cd apps/web && pnpm test -- composer
```

Expected: FAIL — `newTicketBody` does not accept `description`.

- [ ] **Step 3: Teach `newTicketBody` the description**

In `composer.tsx`, add `description: string` to the `form` parameter type and, in the
returned object, beside the existing `teamId` line:

```typescript
    // Omitted rather than sent empty, exactly as `teamId` is and for a kindred reason: a
    // folded composer must put the same bytes on the wire it put before templates existed,
    // so that the fast path cannot be slowed or changed by a feature it never uses.
    description: form.description ? form.description : undefined,
```

- [ ] **Step 4: Run it to watch it pass**

```bash
cd apps/web && pnpm test -- composer
```

Expected: PASS.

- [ ] **Step 5: Commit that much before touching the component**

```bash
git add apps/web/src/components/composer.tsx apps/web/src/components/composer.test.tsx
git commit -m "feat(web): the composer body may carry a description

Omitted when empty, as teamId is: a folded composer puts the same bytes on the
wire it put before templates existed.

Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>"
```

- [ ] **Step 6: Give the two panels a controlled mode**

`ticket-labels.tsx` and `ticket-fields.tsx` currently patch a ticket that exists. Add an
optional controlled pair — `value` / `onChange` — and keep the uncontrolled, ticket-patching
path exactly as it is. **Do not fork either file.** A second implementation of a `select`
field's control is the duplication this codebase has spent two increments removing, and the
comment on the new props should say so.

Run `pnpm test` and confirm the existing tests for both still pass unchanged.

- [ ] **Step 7: Write the picker**

Create `apps/web/src/components/template-picker.tsx`: a control for the composer footer
listing templates in two groups — *Kanso* for `teamId === null`, the team's name for the
rest — with a category filter. Categories filter rather than group, because a template
carrying three of them would otherwise appear three times; put that sentence in the file.

- [ ] **Step 8: Unfold the composer**

In `composer.tsx`: hold `templateId`, `filled` and `touched`; render the picker in the
footer; when a template is chosen call `useResolveTemplate` and run `applyTemplate`; render
the description textarea, the label row and the field controls only when `templateId` is
set; mark a field `touched` on its first change; re-resolve when `teamId` changes; on
`Escape` or clearing the picker run `clearTemplate`. Draw `unresolved` as an inline note
under the form — never a modal, never a refusal.

- [ ] **Step 9: Run everything**

```bash
cd apps/web && pnpm test && pnpm build
```

Expected: PASS, clean build.

- [ ] **Step 10: Commit**

```bash
git add apps/web/src/components/composer.tsx apps/web/src/components/template-picker.tsx \
        apps/web/src/components/ticket-labels.tsx apps/web/src/components/ticket-fields.tsx \
        apps/web/src/components/composer.test.tsx
git commit -m "feat(web): choosing a template unfolds the composer

Folded is exactly today's composer — one title field, Enter creates — which its
own header defends as the speed that made it worth building. A permanently
taller form would charge every quick capture for a feature some of them use.

The label and field controls are the ticket page's, given a controlled mode
rather than a second implementation.

Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>"
```

---

## Task 10: The settings screen

**Files:**
- Create: `apps/web/src/components/settings/templates-section.tsx`
- Modify: `apps/web/src/components/settings/panel.tsx`

- [ ] **Step 1: Read the neighbour**

Read `apps/web/src/components/settings/statuses-section.tsx` and
`statuses-section.test.tsx`. It is the closest existing section — a team-scoped editable
catalogue — and this one follows its shape, its copy and its test style.

- [ ] **Step 2: Write the section**

A list grouped by level with categories as filters, and an editor: name, summary,
categories, and the body as a small form — title, description, priority, estimate, plus
labels and fields as free-text names with a hint showing whether each currently matches
something in the team being edited. A member sees their teams' templates; an instance admin
sees both levels and which is which. **No category management screen** — say why in the
file: a category exists because a template names it.

- [ ] **Step 3: Register and run**

Add the section to `panel.tsx` beside the others.

```bash
cd apps/web && pnpm test && pnpm build
```

- [ ] **Step 4: Commit**

```bash
git add apps/web/src/components/settings/templates-section.tsx \
        apps/web/src/components/settings/panel.tsx
git commit -m "feat(web): the templates settings screen

Grouped by level, categories as filters. No category management screen: a
category exists because a template names it and vanishes with the last one.

Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>"
```

---

## Task 11: End to end

**Files:**
- Create: `e2e/tests/31-ticket-templates.spec.ts`

- [ ] **Step 1: Bring up an isolated stack**

```bash
cd /Users/elietreport/Projet/Perso/Kanso
KANSO_AUTH_MODE=dev docker compose -p kanso_e2e up -d --build --wait
```

**Never the default project.** It shares the Postgres holding the real roadmap, and
`e2e/README.md`'s documented reset is `docker compose down -v`, which would destroy that
volume.

- [ ] **Step 2: Read a neighbour**

Read `e2e/tests/29-team-statuses.spec.ts` for the house shape — how it names entities
uniquely rather than truncating, and how it switches identity.

- [ ] **Step 3: Write the spec**

Two scenarios, both from the spec's Testing section:

1. Pick a template in the composer; assert the title, description and label are filled;
   edit one field; create; assert the ticket carries the template's label.
2. A team template naming a label the team does not have: assert the warning is on screen
   **and the ticket is still creatable** — the second half is the point, since a template
   that degrades must not refuse.

- [ ] **Step 4: Run it**

```bash
cd e2e && pnpm exec playwright test 31-ticket-templates
```

- [ ] **Step 5: Commit and tear down**

```bash
git add e2e/tests/31-ticket-templates.spec.ts
git commit -m "test(e2e): a template fills the form, and says what it could not fill

The second scenario is the one worth having: a template that half-resolves warns
and still creates. A template that degrades must not refuse.

Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>"

docker compose -p kanso_e2e down
```

---

## Task 12: The whole thing, once

- [ ] **Step 1: Re-check the migration number against `main` one final time**

```bash
git fetch origin main --quiet
git ls-tree --name-only origin/main apps/api/src/main/resources/db/migration/ | sort -V | tail -3
```

If a `V43` merged while this branch was open, renumber this one to the next free value and
amend the migration commit. This is not optional and it is not paranoia — it is the failure
`V36`'s header records.

- [ ] **Step 2: Full suites**

```bash
cd apps/api && ./gradlew test
cd ../web && pnpm test && pnpm build
```

- [ ] **Step 3: Confirm `apps/web/AGENTS.md`**

`next dev` regenerates it. If it changed, commit it with the work rather than fighting it
out of the tree.

- [ ] **Step 4: Open the pull request**

Body: what a template is, the two levels, and the `V35` answer — a reviewer who knows that
migration will reach for it, and the PR should get there first.

---

## Self-review against the spec

Checked section by section before this plan was saved.

| Spec section | Task |
|---|---|
| The catalogue (schema, two indexes, cascade) | 1 |
| The body (absent vs empty, names not ids, no status/project/assignee) | 2 |
| Categories (many, free text, no management screen) | 1, 3, 10 |
| Resolution on the server, `unresolved` | 4 |
| Access (two levels, viewer, instance admin) | 5, 6 |
| The routes | 6 |
| The form does not yet have the fields to fill | 7, 8, 9 |
| Applying = pre-filling; re-resolve on team change; draft | 8, 9 |
| The screens (composer, settings, no category screen) | 9, 10 |
| What does not move (no Notion, webhook, activity, trash, Caddyfile) | asserted by absence; Task 6 step 6 runs `CaddyRoutingTableTest` |
| Migration, and the `V32` warning | 1, 12 |
| Testing (Kotlin, Vitest, Playwright) | 1–11 |
| Deferred (require_template, children, MCP, per-project) | out of scope, by design |

**Two places where this plan is deliberately less prescriptive**, and the executor should
expect to make a judgement rather than follow a transcript: Task 6's seat test, which must
copy `CustomFieldSeatTest`'s existing MockMvc helpers rather than invent new ones, and Task
9's component work, where the surrounding file's conventions beat anything written here.

**One thing to verify before Task 4**, flagged rather than guessed: `FieldValueCodec`'s
validation signature. This plan calls `values.validate(definition, value)`. If it is spelled
otherwise, follow the repository — the rule is *the definition's own validator, never a
second copy*.

---

## What execution changed

Written after the branch was built, because a plan is a record and a record that quietly
matches the code it produced is worth less than one that says where it was wrong.

**`::jsonb` on every seed, and it is load-bearing.** Task 1's `INSERT` joined two string
literals with `||`. That resolves to `text`, Postgres has no implicit cast from `text` to
`jsonb`, and every seeded row is rejected at migration time without an explicit cast.

**`SortOrder.ASC_NULLS_FIRST` was dropped.** "Kanso's templates first" is an ordering over a
nullable column; it is one `sortedBy` in Kotlin over a list of a dozen rows, against three
SQL dialects of `NULLS FIRST`. Task 3 does it in Kotlin.

**`TemplateBody.fields` is not `Map<String, String>`.** `FieldValueCodec.validate` refuses
`"true"` for a boolean field deliberately — its comment says a field that accepted either
"would be a text field with a checkbox drawn on it". Stringified values would therefore have
made every checkbox and every number in a template unresolvable, while looking exactly like a
bug in `TemplateResolver`. The codec keeps JSON scalars in the type they arrive as.

**`FieldValueCodec` is an `object`, not a bean.** Task 4 called for injecting it. It is
called statically, and there is nothing to inject.

**No bespoke seat test.** Task 6 called for `TicketTemplateSeatTest`. The repository already
has something better: `ReadOnlySeatLeakTest` fires every unsafe mapping as a viewer and
`UnguardedWriteTest` asks whether each write can name its actor, **both enumerating off
`RequestMappingHandlerMapping`** rather than a list somebody typed. They cover these six
routes the moment the controller exists, and a hand-written file would have been a worse
version of a sweep that cannot forget a route.

**The e2e specs live in `e2e/`, not `e2e/tests/`.** Task 11 named a directory that does not
exist.

**An isolated compose project is not enough — the ports collide.** `-p kanso_e2e` namespaces
volumes and containers, not host port bindings, so the first attempt died on
`failed to bind host port for 127.0.0.1:5432: address already in use` against the running
roadmap instance. The triplet is required:

```bash
POSTGRES_PORT=55432 API_PORT=18080 WEB_PORT=13000 KANSO_AUTH_MODE=dev \
  docker compose -p kanso_e2e up -d --build --wait
KANSO_WEB_URL=http://localhost:13000 KANSO_API_URL=http://localhost:18080 \
  pnpm exec playwright test 31-ticket-templates
```

**Task 9 shipped narrower than the spec.** The controlled mode for `ticket-labels.tsx` and
`ticket-fields.tsx` was not built; both are bound to a ticket that already exists, and
retrofitting them is a change to two shared components that deserves its own review. What
shipped is argued in `Follow-ups`.
