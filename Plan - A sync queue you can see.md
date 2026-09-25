# A sync queue you can see — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development
> (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use
> checkbox (`- [ ]`) syntax for tracking.

**Goal:** Owners and admins can see the Notion outbox — what waits, what is pushing, what
failed, and why. Push errors read as one line. The sidebar's sync status shows a progress
bar during a wave and stays pinned to the bottom.

**Architecture:**
- One new read-only admin route, `GET /api/admin/sync/queue`, backed by one listing query
  in `OutboundJobRepository`.
- On the web side:
  - a pure `readableError` shared by the inbox and the new settings section;
  - a client-only `useSyncWave` hook for the bar;
  - a `SyncStatus` component that replaces the `syncSummary` string threaded through five
    files.

**Tech Stack:**
- API: Kotlin, Spring Boot 4.1, `JdbcClient`, Testcontainers Postgres.
- Web: Next, React Query v5, Tailwind utilities, Vitest with Testing Library.

**Spec:** [Spec - A sync queue you can see](https://github.com/Tykok/Kanso/wiki/Spec---A-sync-queue-you-can-see)

**Branch:** `feat/sync-queue-visibility`, cut from `origin/develop`.

## Global Constraints

- Hand-formatted at 100 columns, tabs in Kotlin, two spaces in TS. **Never run a formatter.**
- Comments explain *why*, never restate the line. Read a few in the file before adding one.
- Code, comments and commit messages in English.
- `apps/web` needs **Node 22**: `cd apps/web && pnpm test && pnpm build`.
- `cd apps/api && ./gradlew test` needs a Docker daemon (Testcontainers).
- No migration in this plan. If one turns out to be needed, re-check the highest `V` on
  `develop` immediately before committing.
- `/sync/queue` is behind `requireInstanceAdmin()`, like `/sync/detail`. `/api/admin/sync`
  (the badge) stays open to every member.
- `last_error` is stored verbatim; summarising happens only in the browser.
- The list caps are 50 rows. Counts come from `countsByStatus`, never from list length.

## Review Focus

1. **A Notion property whose name has a space** (`Kanso ID`, `Blocked by`) must come out
   whole in the summary, not as `Kanso`. Pinned in Task 3.
2. **Clicking the sidebar status while already on `/settings`** must open the queue section.
   `?section=` is only read at mount today, so a same-route navigation would change the URL
   and nothing else. Pinned in Task 6 (`useRequestedSection`).
3. **The queue fills while a wave drains.** The bar must step back rather than pass 100% or
   freeze. Pinned in Task 4.
4. **A member clicking `See the queue`** must land on a section they can open, the
   connections card, not on a tab that refuses them. Pinned in Task 6 (`syncQueueHref`).
5. **A job whose entity was deleted** (a `delete` job, or a row gone since) has no label.
   The row must still render its type and id, not a blank. Pinned in Task 1 and Task 6.

---

## File map

**API**
- Modify `apps/api/src/main/kotlin/dev/kanso/repo/OutboundJobRepository.kt`: `QueuedJobRow`,
  `findQueued`, `findFailedRows`.
- Modify `apps/api/src/main/kotlin/dev/kanso/api/SyncAdminController.kt`: `QueuedJob`,
  `SyncQueueResponse`, `GET /sync/queue`.
- Create `apps/api/src/test/kotlin/dev/kanso/outbox/OutboundQueueListingTest.kt`.
- Modify `apps/api/src/test/kotlin/dev/kanso/auth/UnguardedWriteTest.kt`: guard test.

**Web**
- Create `apps/web/src/lib/sync-error.ts` (+ `.test.ts`): `readableError`.
- Modify `apps/web/src/components/inbox/copy.ts` (+ `copy.test.ts`) and `row.tsx`: summary
  plus `Details`.
- Create `apps/web/src/lib/use-sync-wave.ts` (+ `.test.tsx`).
- Create `apps/web/src/lib/sync-status.ts` (+ `.test.ts`): `summaryOf`, `remainingOf`.
- Create `apps/web/src/components/shell/sync-status.tsx` (+ `.test.tsx`).
- Modify `apps/web/src/components/sidebar.tsx`: scroll region plus pinned footer; drop the
  `syncSummary` prop.
- Modify the files that thread `syncSummary`, to drop it:
  - `components/shell/app-shell.tsx`
  - `components/shell/sidebar-frame.tsx`
  - `components/shell/topbar.tsx`
  - `components/mobile-nav.tsx`
- Modify `apps/web/src/lib/queries/core.ts`:
  - `useSyncStatus` polls every 3 s during a wave;
  - add `keys.syncQueue` and `useSyncQueue`.
- Modify `apps/web/src/lib/api/core.ts`: `QueuedJob`, `SyncQueue`, `api.syncQueue`.
- Create `apps/web/src/components/settings/sync-queue-line.ts` (+ `.test.ts`).
- Create `apps/web/src/components/settings/sync-queue-section.tsx` (+ `.test.tsx`).
- Create `apps/web/src/lib/use-requested-section.ts` (+ `.test.tsx`).
- Create `apps/web/src/lib/sync-queue-href.ts` (+ `.test.ts`).
- Modify `apps/web/src/app/(app)/settings/page.tsx`: the `sync-queue` section.
- Modify `apps/web/src/components/settings/connections-section.tsx`: count plus link for
  admins.
- Modify `apps/web/src/components/inbox/bell.tsx` and `apps/web/src/app/(app)/inbox/page.tsx`:
  `See the queue` target.
- Modify `apps/web/src/lib/queries/inbox.ts`: retry also invalidates `["syncQueue"]`.

---

### Task 1: List the queue in the order the worker drains it

**Files:**
- Modify: `apps/api/src/main/kotlin/dev/kanso/repo/OutboundJobRepository.kt`
- Test: `apps/api/src/test/kotlin/dev/kanso/outbox/OutboundQueueListingTest.kt`

**Interfaces:**
- Produces:
  - `data class QueuedJobRow(id: Long, entityType: OutboundEntityType, entityId: UUID,
    operation: OutboundOperation, status: String, attempts: Int,
    nextAttemptAt: OffsetDateTime?, lastError: String?, label: String?)`
  - `fun findQueued(destination: Destination, limit: Int = 50): List<QueuedJobRow>`, which
    returns `pending` and `running` rows.
  - `fun findFailedRows(destination: Destination, limit: Int = 50): List<QueuedJobRow>`,
    which returns `failed` rows, newest first.

- [ ] **Step 1: Write the failing test**

```kotlin
package dev.kanso.outbox

import dev.kanso.PostgresTest
import dev.kanso.auth.hash
import dev.kanso.domain.InstanceRole
import dev.kanso.repo.OutboundJobRepository
import dev.kanso.repo.UserRepository
import dev.kanso.service.TeamService
import org.junit.jupiter.api.BeforeEach
import org.springframework.beans.factory.annotation.Autowired
import org.springframework.jdbc.core.simple.JdbcClient
import org.springframework.security.crypto.password.PasswordEncoder
import org.springframework.transaction.annotation.Transactional
import java.util.UUID
import kotlin.test.Test
import kotlin.test.assertEquals
import kotlin.test.assertNull

/**
 * What the queue screen lists, and in what order.
 *
 * The order is the claim: the top of the list is what moves next, so it has to be
 * `claimBatch`'s order with running jobs above it. Rolled back per test, and the Notion
 * queue emptied first, because other classes commit jobs into the same table.
 */
@Transactional
class OutboundQueueListingTest : PostgresTest() {

	@Autowired lateinit var jobs: OutboundJobRepository
	@Autowired lateinit var jdbc: JdbcClient
	@Autowired lateinit var teams: TeamService
	@Autowired lateinit var users: UserRepository
	@Autowired lateinit var encoder: PasswordEncoder

	@BeforeEach
	fun emptyTheNotionQueue() {
		jdbc.sql("DELETE FROM outbound_jobs WHERE destination = 'notion'").update()
	}

	private fun queue(
		type: OutboundEntityType,
		id: UUID = UUID.randomUUID(),
		status: String = "pending",
		dueInSeconds: Long = 0,
		error: String? = null,
	): UUID {
		jobs.enqueue(Destination.NOTION, type, id, OutboundOperation.UPSERT)
		jdbc.sql(
			"""
			UPDATE outbound_jobs
			   SET status = :status, last_error = :error,
			       next_attempt_at = now() + make_interval(secs => :due)
			 WHERE entity_id = :id
			""".trimIndent()
		)
			.param("status", status).param("error", error).param("due", dueInSeconds)
			.param("id", id)
			.update()
		return id
	}

	@Test
	fun `running jobs come first, then pending ones in the order the worker claims them`() {
		val ticket = queue(OutboundEntityType.TICKET)
		val team = queue(OutboundEntityType.TEAM, dueInSeconds = 60)
		val project = queue(OutboundEntityType.PROJECT, status = "running")

		assertEquals(listOf(project, team, ticket), jobs.findQueued(Destination.NOTION).map { it.entityId })
	}

	@Test
	fun `failed jobs are listed apart, with their reason`() {
		val waiting = queue(OutboundEntityType.TICKET)
		val refused = queue(OutboundEntityType.TICKET, status = "failed", error = "Notion API 400")

		assertEquals(listOf(waiting), jobs.findQueued(Destination.NOTION).map { it.entityId })
		val failed = jobs.findFailedRows(Destination.NOTION).single()
		assertEquals(refused, failed.entityId)
		assertEquals("Notion API 400", failed.lastError)
	}

	@Test
	fun `a row names its entity, and says nothing for one that is gone`() {
		val admin = users.createLocalUser(
			email = "queue-${UUID.randomUUID()}@kanso.test",
			displayName = "Queue admin",
			passwordHash = encoder.hash("correct-horse-battery"),
			role = InstanceRole.ADMIN,
		)
		// `create` enqueues the team's own push, which is the row under test.
		val key = "Q${UUID.randomUUID().toString().take(3).uppercase()}"
		val team = teams.create(admin, "Platform", key, null)
		val gone = queue(OutboundEntityType.TICKET)

		val rows = jobs.findQueued(Destination.NOTION).associateBy { it.entityId }
		assertEquals("Platform", rows.getValue(team.id).label)
		assertNull(rows.getValue(gone).label)
	}

	@Test
	fun `the list stops at its cap and the count does not`() {
		repeat(51) { queue(OutboundEntityType.TICKET) }

		assertEquals(50, jobs.findQueued(Destination.NOTION).size)
		assertEquals(51L, jobs.countsByStatus(Destination.NOTION)["pending"])
	}
}
```

- [ ] **Step 2: Run it to verify it fails**

Run: `cd apps/api && ./gradlew test --tests 'dev.kanso.outbox.OutboundQueueListingTest'`
Expected: compilation FAILS with `Unresolved reference 'findQueued'`.

- [ ] **Step 3: Implement**

In `OutboundJobRepository.kt`, add `import java.time.OffsetDateTime`. Above the class, add:

```kotlin
/**
 * A job as the queue screen lists it: `OutboundJob` plus what only a reader needs.
 *
 * Its own type rather than two more fields on `OutboundJob`, which is what the worker
 * claims with and has no use for when a job is due or what its entity is called.
 */
data class QueuedJobRow(
	val id: Long,
	val entityType: OutboundEntityType,
	val entityId: UUID,
	val operation: OutboundOperation,
	val status: String,
	val attempts: Int,
	val nextAttemptAt: OffsetDateTime?,
	val lastError: String?,
	val label: String?,
)
```

Inside the class, next to `findFailed`:

```kotlin
	private val listed = RowMapper { rs, _ ->
		QueuedJobRow(
			id = rs.getLong("id"),
			entityType = OutboundEntityType.from(rs.text("entity_type")),
			entityId = rs.uuid("entity_id"),
			operation = OutboundOperation.from(rs.text("operation")),
			status = rs.text("status"),
			attempts = rs.getInt("attempts"),
			nextAttemptAt = rs.timestampOrNull("next_attempt_at"),
			lastError = rs.getString("last_error"),
			label = rs.getString("label"),
		)
	}

	/**
	 * The queue screen's rows, named. One statement with a join per entity type rather than
	 * four lookups, because it runs every five seconds while the screen is open. A missing
	 * label is a row that is gone — a delete job, or an entity removed since.
	 */
	private fun listing(where: String, order: String, destination: Destination, limit: Int) =
		jdbc.sql(
			"""
			SELECT j.id, j.entity_type, j.entity_id, j.operation, j.status, j.attempts,
			       j.next_attempt_at, j.last_error,
			       CASE j.entity_type
			            WHEN 'ticket'  THEN t.title
			            WHEN 'project' THEN p.name
			            WHEN 'team'    THEN tm.name
			            WHEN 'doc'     THEN d.title
			       END AS label
			  FROM outbound_jobs j
			  LEFT JOIN tickets t      ON j.entity_type = 'ticket'  AND t.id = j.entity_id
			  LEFT JOIN projects p     ON j.entity_type = 'project' AND p.id = j.entity_id
			  LEFT JOIN teams tm       ON j.entity_type = 'team'    AND tm.id = j.entity_id
			  LEFT JOIN notion_docs d  ON j.entity_type = 'doc'     AND d.id = j.entity_id
			 WHERE j.destination = :destination AND $where
			 ORDER BY $order
			 LIMIT :limit
			""".trimIndent()
		).param("destination", destination.wire).param("limit", limit).query(listed).list()

	/**
	 * What is waiting and what is being pushed, running first and the rest in
	 * [claimBatch]'s order — so the top of the list is what moves next.
	 */
	fun findQueued(destination: Destination, limit: Int = 50): List<QueuedJobRow> = listing(
		where = "j.status IN ('pending', 'running')",
		order = "(j.status = 'running') DESC, j.priority, j.next_attempt_at, j.id",
		destination = destination,
		limit = limit,
	)

	/** [findFailed]'s rows in the listing's shape, so both lists render with one component. */
	fun findFailedRows(destination: Destination, limit: Int = 50): List<QueuedJobRow> = listing(
		where = "j.status = 'failed'",
		order = "j.updated_at DESC",
		destination = destination,
		limit = limit,
	)
```

- [ ] **Step 4: Run it to verify it passes**

Run: `cd apps/api && ./gradlew test --tests 'dev.kanso.outbox.OutboundQueueListingTest'`
Expected: 4 tests PASS.

- [ ] **Step 5: Commit**

```bash
git add apps/api/src/main/kotlin/dev/kanso/repo/OutboundJobRepository.kt \
        apps/api/src/test/kotlin/dev/kanso/outbox/OutboundQueueListingTest.kt
git commit -m "feat(outbox): list the queue in the order the worker drains it"
```

---

### Task 2: `GET /api/admin/sync/queue`, for the configurator

**Files:**
- Modify: `apps/api/src/main/kotlin/dev/kanso/api/SyncAdminController.kt`
- Test: `apps/api/src/test/kotlin/dev/kanso/auth/UnguardedWriteTest.kt`

**Interfaces:**
- Consumes: `findQueued`, `findFailedRows` and `QueuedJobRow` (Task 1).
- Produces, as JSON (nulls omitted by the app's `non_null`):
  - `SyncQueueResponse { counts: Map<String, Long>, queued: List<QueuedJob>,
    failed: List<QueuedJob> }`
  - `QueuedJob { id, entity, entityId, label?, operation, status, attempts, nextAttemptAt?,
    error? }`

- [ ] **Step 1: Write the failing test** — in `UnguardedWriteTest.kt`, right after
  `the mirror's identifiers are the configurator's alone`:

```kotlin
	/**
	 * The queue screen quotes Notion about pages by title, which is `/sync/detail`'s
	 * argument, and so it is refused to a member for the same reason.
	 */
	@Test
	fun `the queue is the configurator's alone`() {
		val refused = mvc.perform(
			MockMvcRequestBuilders.get("/api/admin/sync/queue").header(DevAuthenticationFilter.HEADER, member.email),
		).andReturn().response
		assertEquals(403, refused.status, "a member reads the badge, not the queue: ${refused.contentAsString}")

		val allowed = mvc.perform(
			MockMvcRequestBuilders.get("/api/admin/sync/queue").header(DevAuthenticationFilter.HEADER, admin.email),
		).andReturn().response
		assertEquals(200, allowed.status, "an admin diagnosing the mirror reads it: ${allowed.contentAsString}")
		assertTrue("\"queued\"" in allowed.contentAsString, allowed.contentAsString)
	}
```

- [ ] **Step 2: Run it to verify it fails**

Run: `cd apps/api && ./gradlew test --tests 'dev.kanso.auth.UnguardedWriteTest'`
Expected: FAIL. The admin's request gets `404`, or `200` from Next's catch-all, and not a body
containing `"queued"`.

- [ ] **Step 3: Implement** — in `SyncAdminController.kt`:
  - add `import dev.kanso.repo.QueuedJobRow`;
  - add the two data classes beside `FailedJob`;
  - add the route after `detail()`.

```kotlin
data class QueuedJob(
	val id: Long,
	val entity: String,
	val entityId: String,
	val label: String?,
	val operation: String,
	val status: String,
	val attempts: Int,
	val nextAttemptAt: String?,
	val error: String?,
)

data class SyncQueueResponse(
	val counts: Map<String, Long>,
	val queued: List<QueuedJob>,
	val failed: List<QueuedJob>,
)
```

```kotlin
	/**
	 * The outbox as the queue screen reads it: what waits, what is pushing, what failed.
	 *
	 * Its own route rather than a wider [detail]. That one is read once when the connections
	 * card opens; this one is polled while the screen is open, and the card should not pay
	 * for a join it never draws. Owner or admin on [detail]'s argument: an error string is
	 * Notion talking about a page by title. `counts` is the whole queue, not the lists'
	 * length, which stop at fifty.
	 */
	@GetMapping("/sync/queue")
	@Transactional(readOnly = true)
	fun queue(): SyncQueueResponse {
		requireInstanceAdmin()
		return SyncQueueResponse(
			counts = jobs.countsByStatus(Destination.NOTION),
			queued = jobs.findQueued(Destination.NOTION).map(::wire),
			failed = jobs.findFailedRows(Destination.NOTION).map(::wire),
		)
	}

	private fun wire(row: QueuedJobRow) = QueuedJob(
		id = row.id,
		entity = row.entityType.wire,
		entityId = row.entityId.toString(),
		label = row.label,
		operation = row.operation.wire,
		status = row.status,
		attempts = row.attempts,
		nextAttemptAt = row.nextAttemptAt?.toString(),
		error = row.lastError,
	)
```

- [ ] **Step 4: Run the API suite**

Run: `cd apps/api && ./gradlew test`
Expected: everything PASSES. `CaddyRoutingTableTest` is unaffected: the route is under `/api`.

- [ ] **Step 5: Commit**

```bash
git add apps/api/src/main/kotlin/dev/kanso/api/SyncAdminController.kt \
        apps/api/src/test/kotlin/dev/kanso/auth/UnguardedWriteTest.kt
git commit -m "feat(api): the sync queue, for the person who connected Notion"
```

---

### Task 3: A push error reads as one line

**Files:**
- Create: `apps/web/src/lib/sync-error.ts`, `apps/web/src/lib/sync-error.test.ts`
- Modify: `apps/web/src/components/inbox/copy.ts`, `copy.test.ts`, `row.tsx`

**Interfaces:**
- Produces:
  - `readableError(raw: string | null | undefined): { summary: string; detail?: string } | null`.
    `detail` is present only when it adds something to `summary`.
  - `RowCopy` gains an optional `raw?: string`.

- [ ] **Step 1: Write the failing tests** — `lib/sync-error.test.ts`:

```ts
import { describe, expect, it } from "vitest";
import { readableError } from "./sync-error";

// The homelab's own answer, 2026-09-25, trimmed to the lines that matter.
const REFUSED = [
  "Notion API 400 (validation_error): body failed validation. Fix one:",
  "body.properties.Start.title should be defined, instead was `undefined`.",
  "body.properties.Start.rich_text should be defined, instead was `undefined`.",
  "body.properties.Name.id should be defined, instead was `undefined`.",
].join("\n");

describe("a push error, read by a person", () => {
  it("names the refused properties in the order Notion listed them", () => {
    expect(readableError(REFUSED)).toEqual({
      summary: "Notion refused the page: Start, Name are invalid",
      detail: REFUSED,
    });
  });

  it("keeps a property name that has a space in it whole", () => {
    const raw =
      "Notion API 400 (validation_error): body failed validation. Fix one:\n" +
      "body.properties.Kanso ID.rich_text should be defined, instead was `undefined`.";
    expect(readableError(raw)?.summary).toBe("Notion refused the page: Kanso ID is invalid");
  });

  it("stops at three names", () => {
    const raw = ["Notion API 400 (validation_error): x", ...["A", "B", "C", "D"].map(
      (n) => `body.properties.${n}.date should be defined, instead was \`undefined\`.`,
    )].join("\n");
    expect(readableError(raw)?.summary).toBe("Notion refused the page: A, B, C are invalid");
  });

  it("leaves a one-line error as it is, with nothing to unfold", () => {
    expect(readableError("The target page is locked by another workspace")).toEqual({
      summary: "The target page is locked by another workspace",
    });
  });

  it("keeps the first line of anything else, and the rest behind it", () => {
    expect(readableError("Connection reset\n\tat java.net.Socket")).toEqual({
      summary: "Connection reset",
      detail: "Connection reset\n\tat java.net.Socket",
    });
  });

  it("cuts a very long first line", () => {
    const summary = readableError("x".repeat(400))?.summary ?? "";
    expect(summary.length).toBe(160);
    expect(summary.endsWith("…")).toBe(true);
  });

  it("has nothing to say about nothing", () => {
    expect(readableError(undefined)).toBeNull();
    expect(readableError("   ")).toBeNull();
  });
});
```

In `components/inbox/copy.test.ts`, add inside `describe("what an inbox row says", ...)`:

```ts
  it("summarises Notion's validation list and keeps the raw text to unfold", () => {
    const error =
      "Notion API 400 (validation_error): body failed validation. Fix one:\n" +
      "body.properties.Start.date should be defined, instead was `undefined`.";
    const copy = rowCopy(
      row({ kind: "sync_failed", actor: undefined, payload: { destination: "notion", error } }),
    );
    expect(copy.detail).toBe("Notion refused the page: Start is invalid");
    expect(copy.raw).toBe(error);
  });
```

- [ ] **Step 2: Run them to verify they fail**

Run: `cd apps/web && pnpm vitest run src/lib/sync-error.test.ts src/components/inbox/copy.test.ts`
Expected: FAIL. `sync-error` cannot be resolved; `copy.raw` is `undefined`.

- [ ] **Step 3: Implement** — `lib/sync-error.ts`:

```ts
/**
 * One line a person can read, for an error a far side wrote for a machine.
 *
 * `last_error` keeps the raw text on purpose — it is the only record of what Notion said —
 * so this runs in the browser and never replaces it: `detail` is the raw text, and the row
 * shows it behind a disclosure.
 *
 * Notion answers a bad body with every branch of its union that failed, one line per
 * property per type, so a property that was fine can appear after the one that was not.
 * Order of appearance is the only signal it gives, which is why the names keep it.
 */
export type ReadableError = { summary: string; detail?: string };

const NOTION_VALIDATION = /^Notion API 400 \(validation_error\)/;
// Lazy up to the type key, so a name with a space — `Kanso ID` — survives whole.
const REFUSED_PROPERTY = /body\.properties\.(.+?)\.[a-z_]+ should be/g;
const MAX_NAMES = 3;
const MAX_SUMMARY = 160;

export function readableError(raw: string | null | undefined): ReadableError | null {
  const text = raw?.trim();
  if (!text) return null;

  if (NOTION_VALIDATION.test(text)) {
    const names = [...new Set([...text.matchAll(REFUSED_PROPERTY)].map((m) => m[1]))];
    if (names.length > 0) {
      const shown = names.slice(0, MAX_NAMES);
      const verb = shown.length === 1 ? "is" : "are";
      return { summary: `Notion refused the page: ${shown.join(", ")} ${verb} invalid`, detail: text };
    }
  }

  const first = text.split("\n")[0].trim();
  const summary = first.length > MAX_SUMMARY ? `${first.slice(0, MAX_SUMMARY - 1)}…` : first;
  return summary === text ? { summary } : { summary, detail: text };
}
```

In `components/inbox/copy.ts`:
- add `import { readableError } from "@/lib/sync-error";`;
- add `raw?: string;` to `RowCopy`, with the comment
  `/** The far side's own words, when the detail is a summary of them. */`;
- replace the `sync_failed` case with:

```ts
    case "sync_failed": {
      // A summary rather than the far side's words verbatim: Notion's answer to a bad body
      // is twenty lines of union branches, and the row read as a stack trace. The words are
      // kept in `raw`, unfolded on demand — "the target page is locked" is still actionable.
      const error = readableError(typeof payload.error === "string" ? payload.error : null);
      return {
        // The outbox serves more than Notion now, so the row names who refused rather
        // than assuming. An older server sends no destination and only ever meant
        // Notion, which is what the fallback says.
        sentence: `The ${destinationLabel(payload.destination)} refused this write`,
        detail: error?.summary ?? "The change is kept in the queue.",
        ...(error?.detail ? { raw: error.detail } : {}),
      };
    }
```

In `components/inbox/row.tsx`, replace the `copy.detail` block with:

```tsx
        {copy.detail && (
          <span
            className={cn(
              "text-12 text-muted-foreground",
              // A failure's reason is the actionable part and gets two lines; every
              // other detail is a title and truncates to keep the rows even.
              failure ? "line-clamp-2" : "truncate",
            )}
          >
            {copy.detail}
          </span>
        )}

        {copy.raw && (
          <details className="text-11">
            <summary className="cursor-pointer text-faint hover:text-muted-foreground">
              Details
            </summary>
            <pre className="mt-1 max-h-48 overflow-auto whitespace-pre-wrap font-mono text-11 text-muted-foreground">
              {copy.raw}
            </pre>
          </details>
        )}
```

- [ ] **Step 4: Run them to verify they pass**

Run: `cd apps/web && pnpm vitest run src/lib/sync-error.test.ts src/components/inbox`
Expected: PASS. That includes the existing `copy.test.ts` cases: a one-line error still
`toEqual`s `{ sentence, detail }` with no `raw` key.

- [ ] **Step 5: Commit**

```bash
git add apps/web/src/lib/sync-error.ts apps/web/src/lib/sync-error.test.ts \
        apps/web/src/components/inbox/copy.ts apps/web/src/components/inbox/copy.test.ts \
        apps/web/src/components/inbox/row.tsx
git commit -m "feat(web): a refused push reads as one line, and the rest unfolds"
```

---

### Task 4: The wave in progress, remembered by the client

**Files:**
- Create: `apps/web/src/lib/use-sync-wave.ts`, `apps/web/src/lib/use-sync-wave.test.tsx`

**Interfaces:**
- Produces: `useSyncWave(remaining: number): number | null`. It returns the fraction done,
  in `[0, 1]`, or `null` when the queue is empty.

- [ ] **Step 1: Write the failing test**

```tsx
import { renderHook } from "@testing-library/react";
import { describe, expect, it } from "vitest";
import { useSyncWave } from "./use-sync-wave";

const wave = () => renderHook(({ remaining }) => useSyncWave(remaining), {
  initialProps: { remaining: 0 },
});

describe("how far along the queue is", () => {
  it("draws nothing while the queue is empty", () => {
    expect(wave().result.current).toBeNull();
  });

  it("starts at zero and fills as the wave drains", () => {
    const { result, rerender } = wave();
    rerender({ remaining: 50 });
    expect(result.current).toBe(0);
    rerender({ remaining: 25 });
    expect(result.current).toBe(0.5);
  });

  it("goes away when the queue empties, and the next wave starts over", () => {
    const { result, rerender } = wave();
    rerender({ remaining: 50 });
    rerender({ remaining: 0 });
    expect(result.current).toBeNull();
    rerender({ remaining: 4 });
    expect(result.current).toBe(0);
  });

  it("steps back rather than lying when the queue grows mid-wave", () => {
    const { result, rerender } = wave();
    rerender({ remaining: 10 });
    rerender({ remaining: 5 });
    expect(result.current).toBe(0.5);
    rerender({ remaining: 20 });
    expect(result.current).toBe(0);
    rerender({ remaining: 10 });
    expect(result.current).toBe(0.5);
  });
});
```

- [ ] **Step 2: Run it to verify it fails**

Run: `cd apps/web && pnpm vitest run src/lib/use-sync-wave.test.tsx`
Expected: FAIL, `./use-sync-wave` cannot be resolved.

- [ ] **Step 3: Implement**

```ts
import { useState } from "react";

/**
 * How far the current wave has drained, or `null` when there is nothing in flight.
 *
 * A wave starts at the first non-zero reading and ends at zero. Its size is the largest
 * number of remaining jobs seen in between, so a queue that grows mid-wave raises the peak
 * and the bar steps back rather than passing 100%. Remembered here rather than on the
 * server: a reload restarts the bar from what is left, and the count beside it stays the
 * authoritative number. A server-side wave would need a rule for what opens one and a row
 * to keep it in, for a bar that is decoration on a correct count.
 *
 * State adjusted during render rather than in an effect, so the bar never paints one frame
 * with the previous wave's peak.
 */
export function useSyncWave(remaining: number): number | null {
  const [peak, setPeak] = useState(0);
  const next = remaining > 0 ? Math.max(peak, remaining) : 0;
  if (next !== peak) setPeak(next);
  return remaining > 0 ? (next - remaining) / next : null;
}
```

- [ ] **Step 4: Run it to verify it passes**

Run: `cd apps/web && pnpm vitest run src/lib/use-sync-wave.test.tsx`
Expected: 4 tests PASS.

- [ ] **Step 5: Commit**

```bash
git add apps/web/src/lib/use-sync-wave.ts apps/web/src/lib/use-sync-wave.test.tsx
git commit -m "feat(web): remember how big the sync wave was, to say how far along it is"
```

---

### Task 5: `SyncStatus`, pinned to the bottom of the sidebar

**Files:**
- Create: `apps/web/src/lib/sync-status.ts` (+ `.test.ts`)
- Create: `apps/web/src/components/shell/sync-status.tsx` (+ `.test.tsx`)
- Modify:
  - `apps/web/src/lib/queries/core.ts` (`useSyncStatus`)
  - `apps/web/src/components/sidebar.tsx`
  - `components/shell/app-shell.tsx`
  - `components/shell/sidebar-frame.tsx`
  - `components/shell/topbar.tsx`
  - `components/mobile-nav.tsx`

**Interfaces:**
- Consumes: `useSyncWave` (Task 4).
- Produces:
  - `remainingOf(status: SyncStatus | undefined): number`
  - `summaryOf(status: SyncStatus | undefined): string`
  - `<SyncStatus canConfigure={boolean} />`
  - `Sidebar` loses its `syncSummary` prop, and so do `SidebarFrame`, `SidebarReveal`,
    `Topbar` and `MobileNavDrawer`.

- [ ] **Step 1: Write the failing tests** — `lib/sync-status.test.ts`:

```ts
import { describe, expect, it } from "vitest";
import { remainingOf, summaryOf } from "./sync-status";

const status = (jobs: Record<string, number>, over = {}) => ({
  mirrorEnabled: true,
  bootstrapped: true,
  jobs,
  ...over,
});

describe("the sidebar's sync line", () => {
  it("counts what is waiting and what is being pushed as remaining", () => {
    expect(remainingOf(status({ pending: 3, running: 2, done: 40 }))).toBe(5);
    expect(remainingOf(undefined)).toBe(0);
  });

  it("says what is left and what failed", () => {
    expect(summaryOf(status({ pending: 3, running: 2, failed: 1 }))).toBe(
      "Notion: connected · 5 queued · 1 failed",
    );
  });

  it("says when the mirror has nowhere to write yet", () => {
    expect(summaryOf(status({ pending: 51 }, { bootstrapped: false }))).toBe(
      "Notion: not bootstrapped · 51 queued",
    );
  });

  it("says the mirror is off, and nothing before the first answer", () => {
    expect(summaryOf(status({}, { mirrorEnabled: false }))).toBe("Notion mirror off");
    expect(summaryOf(undefined)).toBe("");
  });
});
```

`components/shell/sync-status.test.tsx`:

```tsx
import { render, screen } from "@testing-library/react";
import { beforeEach, describe, expect, it, vi } from "vitest";
import { SyncStatus } from "./sync-status";

const reading = vi.hoisted(() => ({ current: undefined as unknown }));

vi.mock("@/lib/queries", async (importOriginal) => {
  const actual = await importOriginal<typeof import("@/lib/queries")>();
  return { ...actual, useSyncStatus: () => ({ data: reading.current }) };
});

const jobs = (j: Record<string, number>) => ({ mirrorEnabled: true, bootstrapped: true, jobs: j });

describe("the sync status at the foot of the sidebar", () => {
  beforeEach(() => {
    reading.current = undefined;
  });

  it("draws no bar when nothing is left", () => {
    reading.current = jobs({ done: 12 });
    render(<SyncStatus canConfigure />);
    expect(screen.queryByRole("progressbar")).toBeNull();
  });

  it("draws a bar while a wave drains", () => {
    reading.current = jobs({ pending: 8, running: 2 });
    render(<SyncStatus canConfigure />);
    expect(screen.getByRole("progressbar")).toBeTruthy();
  });

  it("links an admin to the queue, and gives a member the words only", () => {
    reading.current = jobs({ pending: 1 });
    const { unmount } = render(<SyncStatus canConfigure />);
    expect(screen.getByRole("link").getAttribute("href")).toBe("/settings?section=sync-queue");
    unmount();

    render(<SyncStatus canConfigure={false} />);
    expect(screen.queryByRole("link")).toBeNull();
    expect(screen.getByText("Notion: connected · 1 queued")).toBeTruthy();
  });
});
```

- [ ] **Step 2: Run them to verify they fail**

Run: `cd apps/web && pnpm vitest run src/lib/sync-status.test.ts src/components/shell/sync-status.test.tsx`
Expected: FAIL, both modules unresolved.

- [ ] **Step 3: Implement** — `lib/sync-status.ts`:

```ts
import type { SyncStatus } from "@/lib/api";

/**
 * What is still to push: waiting *and* in flight. The line used to count `pending` alone,
 * so a batch of ten claimed at once read as "0 queued" while all ten were on the wire.
 */
export function remainingOf(status: SyncStatus | undefined): number {
  return (status?.jobs.pending ?? 0) + (status?.jobs.running ?? 0);
}

export function summaryOf(status: SyncStatus | undefined): string {
  if (!status) return "";
  if (!status.mirrorEnabled) return "Notion mirror off";
  const remaining = remainingOf(status);
  const failed = status.jobs.failed ?? 0;
  return [
    `Notion: ${status.bootstrapped ? "connected" : "not bootstrapped"}`,
    remaining > 0 ? `${remaining} queued` : null,
    failed > 0 ? `${failed} failed` : null,
  ]
    .filter(Boolean)
    .join(" · ");
}
```

`components/shell/sync-status.tsx`:

```tsx
"use client";

import Link from "next/link";
import { useSyncStatus } from "@/lib/queries";
import { remainingOf, summaryOf } from "@/lib/sync-status";
import { useSyncWave } from "@/lib/use-sync-wave";

/**
 * The mirror's state, at the foot of the sidebar and in the mobile drawer.
 *
 * One component rather than a string threaded through five files, so the two places
 * cannot drift. A link only for a configurator: the queue section is refused to anyone
 * else, and a link that leads to a refusal is worse than words.
 */
export function SyncStatus({ canConfigure }: { canConfigure: boolean }) {
  const sync = useSyncStatus();
  const progress = useSyncWave(remainingOf(sync.data));
  const text = summaryOf(sync.data);
  if (!text) return null;

  return (
    <div className="flex flex-col gap-1.5 text-11 text-faint">
      {canConfigure ? (
        <Link href="/settings?section=sync-queue" className="hover:text-muted-foreground">
          {text}
        </Link>
      ) : (
        <span>{text}</span>
      )}
      {progress !== null && (
        <div
          role="progressbar"
          aria-label="Notion sync progress"
          aria-valuemin={0}
          aria-valuemax={100}
          aria-valuenow={Math.round(progress * 100)}
          className="h-1 overflow-hidden rounded-full bg-accent"
        >
          <div
            className="h-full bg-primary transition-[width] duration-500"
            style={{ width: `${progress * 100}%` }}
          />
        </div>
      )}
    </div>
  );
}
```

In `lib/queries/core.ts`, replace `useSyncStatus`. Add `import { remainingOf } from "@/lib/sync-status";`
if the file's imports do not already cover it.

```ts
/**
 * Every ten seconds, and every three while a wave drains: at ten, a fifty-job wave that
 * Notion's rate limit empties in about twenty seconds would move the bar in two jumps.
 */
export const useSyncStatus = () =>
  useQuery({
    queryKey: keys.sync,
    queryFn: api.syncStatus,
    refetchInterval: (query) => (remainingOf(query.state.data) > 0 ? 3_000 : 10_000),
  });
```

In `components/sidebar.tsx`:
- remove `syncSummary` from `Sidebar`'s props and type;
- import `SyncStatus` from `@/components/shell/sync-status`;
- import `useMe` from `@/lib/queries` and `canConfigure` from `@/lib/seat`;
- inside the component, add `const me = useMe();`;
- restructure the return so the `<aside>` no longer scrolls itself:

```tsx
  return (
    // The column scrolls and its foot does not: the sync status is something you glance
    // at, and on a short window it used to scroll away with the navigation above it.
    <aside className="flex min-h-0 w-full flex-col bg-card">
      <div className="flex min-h-0 flex-1 flex-col gap-[22px] overflow-y-auto px-2.5 py-4">
        {/* …everything the aside held before, unchanged, down to and including the
            `mt-auto` block with the checklist and `Show archived` — minus its last
            `<div className="text-11 text-faint">{syncSummary}</div>` line… */}
      </div>
      <div className="border-t border-border px-4 py-3">
        <SyncStatus canConfigure={canConfigure(me.data?.user.instanceRole)} />
      </div>
    </aside>
  );
```

Move the existing children into the inner `div` verbatim; only the wrapper changes. Delete
the old `{syncSummary}` line.

Then drop the prop along its path:
- `app-shell.tsx`: delete `const mirrorSummary = …` (lines 175-181) and `const sync =
  useSyncStatus();`. Remove `useSyncStatus` from the import on line 11 if nothing else uses
  it. Remove `syncSummary={mirrorSummary}` from `<SidebarFrame>` and `<Topbar>`.
- `sidebar-frame.tsx`: remove `syncSummary` from `SidebarFrame`'s and `SidebarReveal`'s props
  and from the three `<Sidebar … syncSummary={syncSummary} />` / `<SidebarReveal …>` calls.
- `topbar.tsx`: remove the `syncSummary` prop and pass `<MobileNavDrawer ctx={ctx} />`.
- `mobile-nav.tsx`: `MobileNavDrawer({ ctx }: { ctx: ActionContext })`, and
  `<Sidebar ctx={ctx} onNavigate={() => setOpen(false)} />`.

- [ ] **Step 4: Run the web suite and the type check**

Run: `cd apps/web && pnpm test && pnpm build`
Expected: PASS. The build's type check fails on any `syncSummary` still passed somewhere,
which is how a missed call site shows up.

- [ ] **Step 5: Commit**

```bash
git add apps/web/src/lib/sync-status.ts apps/web/src/lib/sync-status.test.ts \
        apps/web/src/components/shell apps/web/src/components/sidebar.tsx \
        apps/web/src/components/mobile-nav.tsx apps/web/src/lib/queries/core.ts
git commit -m "feat(web): the sync status sits at the foot of the sidebar, with a bar while it drains"
```

---

### Task 6: The `Sync queue` section

**Files:**
- Modify: `apps/web/src/lib/api/core.ts`, `apps/web/src/lib/queries/core.ts`,
  `apps/web/src/lib/queries/inbox.ts`
- Create: `apps/web/src/components/settings/sync-queue-line.ts` (+ `.test.ts`)
- Create: `apps/web/src/components/settings/sync-queue-section.tsx` (+ `.test.tsx`)
- Create: `apps/web/src/lib/use-requested-section.ts` (+ `.test.tsx`)
- Create: `apps/web/src/lib/sync-queue-href.ts` (+ `.test.ts`)
- Modify: `apps/web/src/app/(app)/settings/page.tsx`,
  `apps/web/src/components/settings/connections-section.tsx`,
  `apps/web/src/components/inbox/bell.tsx`, `apps/web/src/app/(app)/inbox/page.tsx`

**Interfaces:**
- Consumes: `GET /api/admin/sync/queue` (Task 2), `readableError` (Task 3).
- Produces:
  - `type QueuedJob`, `type SyncQueue`, `api.syncQueue()`, `keys.syncQueue`,
    `useSyncQueue()`;
  - `queueLine(job: QueuedJob, now: Date): { state: string; reason: ReadableError | null }`;
  - `useRequestedSection<T extends string>(requested: T | null, fallback: T): [T, (s: T) => void]`;
  - `syncQueueHref(canConfigure: boolean): string`.

- [ ] **Step 1: Write the failing tests** — `components/settings/sync-queue-line.test.ts`:

```ts
import { describe, expect, it } from "vitest";
import type { QueuedJob } from "@/lib/api";
import { queueLine } from "./sync-queue-line";

const NOW = new Date("2026-09-25T17:00:00Z");
const job = (over: Partial<QueuedJob>): QueuedJob => ({
  id: 1,
  entity: "project",
  entityId: "5e1acffe-fb7b-4f9c-b18a-ae84d95e5e05",
  operation: "upsert",
  status: "pending",
  attempts: 0,
  ...over,
});

describe("what a queue row says", () => {
  it("says a claimed job is being pushed", () => {
    expect(queueLine(job({ status: "running" }), NOW).state).toBe("Pushing");
  });

  it("says a due job is waiting", () => {
    expect(queueLine(job({ nextAttemptAt: "2026-09-25T16:59:00Z" }), NOW).state).toBe("Waiting");
  });

  it("counts down to the next try, with the reason it was put back", () => {
    const line = queueLine(
      job({
        nextAttemptAt: "2026-09-25T17:00:12Z",
        error: "No Notion database registered for 'teams' — run the bootstrap first",
      }),
      NOW,
    );
    expect(line.state).toBe("Retry in 12 s");
    expect(line.reason?.summary).toBe(
      "No Notion database registered for 'teams' — run the bootstrap first",
    );
  });

  it("switches to minutes past one", () => {
    expect(queueLine(job({ nextAttemptAt: "2026-09-25T17:04:30Z" }), NOW).state).toBe(
      "Retry in 5 min",
    );
  });

  it("says how many tries a failure took", () => {
    expect(queueLine(job({ status: "failed", attempts: 1 }), NOW).state).toBe(
      "Failed after 1 attempt",
    );
    expect(queueLine(job({ status: "failed", attempts: 8 }), NOW).state).toBe(
      "Failed after 8 attempts",
    );
  });
});
```

`components/settings/sync-queue-section.test.tsx`:

```tsx
import { render, screen } from "@testing-library/react";
import { describe, expect, it, vi } from "vitest";
import { SyncQueueSection } from "./sync-queue-section";

vi.mock("@/lib/queries", async (importOriginal) => {
  const actual = await importOriginal<typeof import("@/lib/queries")>();
  return {
    ...actual,
    useRetryFailedPushes: () => ({ mutate: vi.fn(), isPending: false }),
    useSyncQueue: () => ({
      dataUpdatedAt: Date.parse("2026-09-25T17:00:00Z"),
      data: {
        counts: { pending: 51, running: 1, failed: 1 },
        queued: [
          { id: 1, entity: "team", entityId: "a1b2c3d4-0000-0000-0000-000000000000",
            label: "Platform", operation: "upsert", status: "running", attempts: 1 },
          { id: 2, entity: "ticket", entityId: "deadbeef-0000-0000-0000-000000000000",
            operation: "delete", status: "pending", attempts: 0 },
        ],
        failed: [
          { id: 3, entity: "project", entityId: "5e1acffe-0000-0000-0000-000000000000",
            label: "Roadmap", operation: "upsert", status: "failed", attempts: 8,
            error: "Notion API 400 (validation_error): x\n" +
              "body.properties.Start.date should be defined, instead was `undefined`." },
        ],
      },
    }),
  };
});

describe("the sync queue section", () => {
  it("counts the whole queue, not the rows it lists", () => {
    render(<SyncQueueSection />);
    expect(screen.getByText("51 waiting")).toBeTruthy();
  });

  it("names a row by its entity, and by type and id when the entity is gone", () => {
    render(<SyncQueueSection />);
    expect(screen.getByText("Platform")).toBeTruthy();
    expect(screen.getByText("ticket deadbeef")).toBeTruthy();
  });

  it("reads a failure as one line", () => {
    render(<SyncQueueSection />);
    expect(screen.getByText("Notion refused the page: Start is invalid")).toBeTruthy();
    expect(screen.getByText("Failed after 8 attempts")).toBeTruthy();
  });
});
```

`lib/use-requested-section.test.tsx`:

```tsx
import { act, renderHook } from "@testing-library/react";
import { describe, expect, it } from "vitest";
import { useRequestedSection } from "./use-requested-section";

describe("the settings tab the address asked for", () => {
  it("opens on the requested tab, or the fallback", () => {
    expect(renderHook(() => useRequestedSection("github", "appearance")).result.current[0]).toBe(
      "github",
    );
    expect(renderHook(() => useRequestedSection(null, "appearance")).result.current[0]).toBe(
      "appearance",
    );
  });

  it("follows a new request while already on the page", () => {
    const { result, rerender } = renderHook(
      ({ requested }) => useRequestedSection<string>(requested, "appearance"),
      { initialProps: { requested: null as string | null } },
    );
    act(() => result.current[1]("people"));
    expect(result.current[0]).toBe("people");
    rerender({ requested: "sync-queue" });
    expect(result.current[0]).toBe("sync-queue");
  });
});
```

`lib/sync-queue-href.test.ts`:

```ts
import { describe, expect, it } from "vitest";
import { syncQueueHref } from "./sync-queue-href";

describe("where See the queue goes", () => {
  it("takes a configurator to the queue and a member to what they can read", () => {
    expect(syncQueueHref(true)).toBe("/settings?section=sync-queue");
    expect(syncQueueHref(false)).toBe("/settings?section=connections");
  });
});
```

- [ ] **Step 2: Run them to verify they fail**

Run: `cd apps/web && pnpm vitest run src/components/settings/sync-queue-line.test.ts src/components/settings/sync-queue-section.test.tsx src/lib/use-requested-section.test.tsx src/lib/sync-queue-href.test.ts`
Expected: FAIL, all four modules unresolved.

- [ ] **Step 3: Implement the data layer** — `lib/api/core.ts`, beside `SyncDetail`:

```ts
/** One outbox row as `GET /api/admin/sync/queue` lists it — `SyncAdminController.queue`. */
export type QueuedJob = {
  id: number;
  entity: string;
  entityId: string;
  label?: string;
  operation: string;
  status: "pending" | "running" | "failed";
  attempts: number;
  nextAttemptAt?: string;
  error?: string;
};

export type SyncQueue = {
  counts: Record<string, number>;
  queued: QueuedJob[];
  failed: QueuedJob[];
};
```

In the `api` object, after `syncDetail`:
`syncQueue: () => request<SyncQueue>("/api/admin/sync/queue"),`

In `lib/queries/core.ts`, add `syncQueue: ["syncQueue"] as const,` to `keys` after
`syncDetail`, and after `useSyncDetail`:

```ts
/** Watched rather than read once: the screen exists to see the queue move. */
export const useSyncQueue = () =>
  useQuery({ queryKey: keys.syncQueue, queryFn: api.syncQueue, refetchInterval: 5_000 });
```

In `lib/queries/inbox.ts`, `useRetryFailedPushes`'s `onSuccess`, after the `syncDetail`
line: `client.invalidateQueries({ queryKey: ["syncQueue"] });`

- [ ] **Step 4: Implement the pure helpers** — `components/settings/sync-queue-line.ts`:

```ts
import type { QueuedJob } from "@/lib/api";
import { type ReadableError, readableError } from "@/lib/sync-error";

/**
 * What one queue row says. A deferral refunds its attempt, so a job put back forever
 * reads `attempts = 0` with a reason — the stuck mirror this screen was built for — and
 * the reason is what tells it apart from a job that has simply not been tried yet.
 */
export function queueLine(job: QueuedJob, now: Date): { state: string; reason: ReadableError | null } {
  const reason = readableError(job.error);
  if (job.status === "running") return { state: "Pushing", reason };
  if (job.status === "failed") {
    return {
      state: `Failed after ${job.attempts} ${job.attempts === 1 ? "attempt" : "attempts"}`,
      reason,
    };
  }
  const wait = job.nextAttemptAt ? Date.parse(job.nextAttemptAt) - now.getTime() : 0;
  if (wait <= 0) return { state: "Waiting", reason };
  const seconds = Math.ceil(wait / 1000);
  return {
    state: seconds < 60 ? `Retry in ${seconds} s` : `Retry in ${Math.ceil(seconds / 60)} min`,
    reason,
  };
}
```

`lib/use-requested-section.ts`:

```ts
import { useState } from "react";

/**
 * The settings tab: the one the address asked for, then whatever is pressed.
 *
 * Read at mount, as before, so pressing a tab never has to write the URL. A *new* request
 * — the sidebar's link to the queue, followed while already on `/settings` — is a
 * same-route navigation that does not remount the page, and read-once would leave the tab
 * where it was. So a change in the request is followed, and nothing else is.
 */
export function useRequestedSection<T extends string>(
  requested: T | null,
  fallback: T,
): [T, (section: T) => void] {
  const [section, setSection] = useState<T>(requested ?? fallback);
  const [seen, setSeen] = useState(requested);
  if (requested !== seen) {
    setSeen(requested);
    if (requested !== null) setSection(requested);
  }
  return [section, setSection];
}
```

`lib/sync-queue-href.ts`:

```ts
/**
 * Where `See the queue` on a refused push goes. The queue section is the configurator's;
 * a member lands on the connections card, which still says how many writes were refused.
 */
export const syncQueueHref = (canConfigure: boolean) =>
  canConfigure ? "/settings?section=sync-queue" : "/settings?section=connections";
```

- [ ] **Step 5: Implement the section** — `components/settings/sync-queue-section.tsx`:

```tsx
"use client";

import { useMemo } from "react";
import type { QueuedJob } from "@/lib/api";
import { useRetryFailedPushes, useSyncQueue } from "@/lib/queries";
import { SettingsInline, SettingsNote } from "./field";
import { queueLine } from "./sync-queue-line";

/**
 * The Notion outbox, read-only: what waits, what is pushing, what failed, and why.
 *
 * Built because 51 jobs once sat deferred for days with their reason in `last_error` and
 * no screen reading it. The one write here is `Retry failed`, the route the inbox row
 * already calls.
 */
export function SyncQueueSection() {
  const queue = useSyncQueue();
  const retry = useRetryFailedPushes();
  // The time of the answer, not of the render: a countdown computed against a clock the
  // data was not read at would drift between polls.
  const now = useMemo(() => new Date(queue.dataUpdatedAt), [queue.dataUpdatedAt]);
  const counts = queue.data?.counts ?? {};

  return (
    <section className="flex flex-col gap-6">
      <h2 className="text-21 font-medium tracking-tight">Sync queue</h2>

      <div className="flex gap-4 text-13 text-muted-foreground">
        <span>{counts.running ?? 0} pushing</span>
        <span>{counts.pending ?? 0} waiting</span>
        <span className={(counts.failed ?? 0) > 0 ? "text-urgent" : undefined}>
          {counts.failed ?? 0} failed
        </span>
      </div>

      <Rows title="In the queue" jobs={queue.data?.queued ?? []} now={now} empty="Nothing waiting." />

      <Rows title="Refused" jobs={queue.data?.failed ?? []} now={now} empty="Nothing refused." />
      {(queue.data?.failed.length ?? 0) > 0 && (
        <SettingsInline>
          <button className="button" disabled={retry.isPending} onClick={() => retry.mutate()}>
            Retry failed
          </button>
        </SettingsInline>
      )}
    </section>
  );
}

function Rows({ title, jobs, now, empty }: { title: string; jobs: QueuedJob[]; now: Date; empty: string }) {
  return (
    <div className="flex flex-col gap-2.5 rounded-lg bg-card p-4">
      <span className="text-13 font-medium">{title}</span>
      {jobs.length === 0 ? (
        <SettingsNote>{empty}</SettingsNote>
      ) : (
        <div className="flex flex-col gap-0.5 text-12">
          {jobs.map((job) => (
            <Row key={job.id} job={job} now={now} />
          ))}
        </div>
      )}
    </div>
  );
}

function Row({ job, now }: { job: QueuedJob; now: Date }) {
  const { state, reason } = queueLine(job, now);
  return (
    <div className="grid grid-cols-[1fr_auto] items-start gap-x-2.5 rounded-sm bg-background px-2.5 py-1.5">
      {/* A gone entity has no name left to give, so its type and the head of its id stand in. */}
      <span className="truncate">{job.label ?? `${job.entity} ${job.entityId.slice(0, 8)}`}</span>
      <span className="text-11 text-faint">{state}</span>
      {reason && (
        <div className="col-span-2 text-muted-foreground">
          <span className="line-clamp-2">{reason.summary}</span>
          {reason.detail && (
            <details className="text-11">
              <summary className="cursor-pointer text-faint">Details</summary>
              <pre className="mt-1 max-h-48 overflow-auto whitespace-pre-wrap font-mono">{reason.detail}</pre>
            </details>
          )}
        </div>
      )}
    </div>
  );
}
```

- [ ] **Step 6: Wire the entry points**

`app/(app)/settings/page.tsx`:
- add `| "sync-queue"` to `SectionId`, and `"sync-queue": "Sync queue",` to `SECTION_NAMES`
  after `connections`;
- add `"sync-queue",` right after `"connections",` in the configurator array only;
- replace the `useState` initialiser block with the hook, keeping the existing comment above
  it and appending one line:
  `// A new request while already here is followed too — see useRequestedSection.`

```tsx
  const requested = useSearchParams().get("section");
  const [section, setSection] = useRequestedSection<SectionId>(
    requested !== null && requested in SECTION_NAMES ? (requested as SectionId) : null,
    "appearance",
  );
```

- add `import { useRequestedSection } from "@/lib/use-requested-section";` and
  `import { SyncQueueSection } from "@/components/settings/sync-queue-section";`;
- in `<main>`, after the `people` line:
  `{section === "sync-queue" && canConfigure && <SyncQueueSection />}`.
- Remove `useState` from the React import if nothing else in the file uses it.

`components/settings/connections-section.tsx`, the `failedCount > 0` block:
- delete `const failed = detail.data?.failed ?? [];`, and delete `useSyncDetail` and
  `const detail = …` if `grep -n "detail\." connections-section.tsx` finds no other use;
- replace the `failed.map(…)` rows and the `Retry all` inline for a configurator with a link,
  and keep the member's `SettingsNote` as it is:

```tsx
          {canConfigure && (
            <SettingsInline>
              {/* One home for the failures: the rows and their reasons moved to the queue
                  section, and this card keeps the count a member can read too. */}
              <Link className="button" href="/settings?section=sync-queue">
                Open the sync queue
              </Link>
            </SettingsInline>
          )}
```

- add `import Link from "next/link";`;
- delete the now-unused `useRetryFailedPushes` import, `const retryPushes = …`, and the
  `SettingsNote` about retrying.

`components/inbox/bell.tsx` and `app/(app)/inbox/page.tsx`:
- add `useMe` to the `@/lib/queries` import, plus `import { canConfigure } from "@/lib/seat";`
  and `import { syncQueueHref } from "@/lib/sync-queue-href";`;
- inside the component: `const me = useMe();` and
  `const queueHref = syncQueueHref(canConfigure(me.data?.user.instanceRole));`;
- replace each `router.push("/settings")` in an `onSeeQueue` with `router.push(queueHref)`:
  one in `bell.tsx`, two in `inbox/page.tsx`.

- [ ] **Step 7: Run the web suite and the build**

Run: `cd apps/web && pnpm test && pnpm build`
Expected: PASS. `connections-section.test.tsx` still passes: its mocks return
`useSyncStatus: { data: undefined }`, so the block it no longer draws is never reached.

- [ ] **Step 8: Commit**

```bash
git add apps/web/src
git commit -m "feat(web): a sync queue section, where a refused push says why"
```

---

### Task 7: See it working

- [ ] **Step 1:** Bring the stack up from the repository root on an isolated project name and
  ports (see `e2e/README.md`):
  `KANSO_AUTH_MODE=dev docker compose -p kanso_queue up -d --build --wait`
- [ ] **Step 2:** Sign in as an admin and open Settings → Sync queue: the counts and both
  empty states render. Then reconcile (`POST /api/admin/notion/reconcile`). With no Notion
  token the handler marks every row `DISABLED` and completes it, so the wave drains in
  seconds. Watch the sidebar bar appear, fill, and unmount. (A deferred row with its reason
  needs a token and no bootstrap, which is exactly the homelab's state before PR #21: check
  that one against the instance after deploying.)
- [ ] **Step 3:** Shrink the window height until the navigation scrolls. The sync status stays
  pinned at the foot.
- [ ] **Step 4:** While on Settings → Appearance, click the sidebar status. The Sync queue tab
  opens.
- [ ] **Step 5:** Stop the stack: `docker compose -p kanso_queue down`.
