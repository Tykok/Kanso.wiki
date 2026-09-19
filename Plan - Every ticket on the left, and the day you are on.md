# Every ticket on the left — implementation plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development
> (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps
> use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Dissolve the timeline's tray into a grouped, sorted, paged left column, and give
`late` back its meaning.

**Architecture:** Nine tasks, in two halves that can be reviewed separately. Tasks 1–3 are
the server: `late` splits into a fact and a forecast, the filter learns the fact, and the
timeline response stops separating scheduled work from unscheduled. Tasks 4–8 are the
screen. The engine — `timeline-geometry.ts`, `arrows.tsx`, `Cascade`, `CriticalPath`, the
drag and resize gestures — is not touched by any of them.

**Tech Stack:** Kotlin / Spring Boot / Exposed on the API side; Next, React, TanStack Query,
TanStack Virtual, Vitest on the web side; Playwright for e2e; Testcontainers for Kotlin.

**Spec:** [Every ticket on the left, and the day you are on](https://github.com/Tykok/Kanso/wiki/Spec---Every-ticket-on-the-left,-and-the-day-you-are-on)

## Global Constraints

- **Hand-formatted at 100 columns. Never run a formatter.** The one exception this codebase
  already makes is a long Tailwind `className` string; `composer.tsx` and the timeline
  components have several, and breaking one is worse than exceeding the column.
- **Code, comments, commit messages and PR bodies in English.**
- **Comments explain *why*.** The timeline components carry unusually dense argument —
  `grid.tsx` on local civil days, `arrows.tsx` on routed paths, `TimelineService` on the
  uncapped closure. Read the neighbour before writing.
- **No migration in this plan.** Everything here is derived per request or is view state. If
  a task seems to need a `V<n+1>`, stop: it has drifted out of scope.
- **Node 22** for `apps/web`. **Docker daemon up** for `./gradlew test`.
- **e2e needs four variables, not three.** `-p kanso_e2e` namespaces volumes and containers
  but not host ports, and `KANSO_WEB_ORIGIN` still defaults to `:3000`, so the API answers
  the browser a CORS 403 and the page hangs on *Loading…*:
  ```bash
  POSTGRES_PORT=55432 API_PORT=18080 WEB_PORT=13000 \
    KANSO_AUTH_MODE=dev KANSO_WEB_ORIGIN=http://localhost:13000 \
    docker compose -p kanso_e2e up -d --build --wait
  ```
  **Never the default `kanso` project** — it holds the real roadmap, and `down -v` there
  destroys it.
- Branch: `feat/timeline-column`, cut from `main`.

---

## File Structure

**API — modified**

| File | Change |
|---|---|
| `service/TimelineService.kt` | `late`/`slipping`, drop `unscheduled`, page and sort the rows |
| `service/TicketFilterVocabulary.kt` | one key: `late` |
| `repo/TicketQueryRepository.kt` | the `late` predicate |
| `api/TimelineController.kt` | `sort`, `page`, `hideCompleted` parameters |

**Web — created**

| File | Responsibility |
|---|---|
| `components/timeline/column.tsx` | The left column: groups, headings, sort control |
| `components/timeline/rows.ts` | Pure: tickets + projects + teams → rows. Tested alone |
| `components/timeline/today-button.tsx` | The button and its disabled rule |

**Web — modified**

- `components/timeline/view.tsx` — tray gone, column in, paging wired to the virtualiser
- `components/timeline/row.tsx` — a row with no dates draws no bar
- `components/timeline/bar-style.ts` — `slipping` replaces `late` as a `BarState`; new
  `late`; accessible names corrected
- `components/timeline/tray.tsx` — **deleted**
- `lib/api/core.ts` — `TimelineTicket.late` meaning changes, `slipping` added,
  `unscheduled` removed
- `lib/timeline-geometry.ts` — a `visibleDays` helper for the Today button, if one is needed

**e2e — created:** `e2e/32-timeline-column.spec.ts`

---

## Task 1: A fact and a forecast

**Files:**
- Modify: `apps/api/src/main/kotlin/dev/kanso/service/TimelineService.kt`
- Modify: `apps/web/src/components/timeline/bar-style.ts` (names only, in the same commit)
- Test: `apps/api/src/test/kotlin/dev/kanso/service/TimelineLateTest.kt`

**Interfaces:**
- Produces: `TimelineTicket.late: Boolean` (due passed, category open) and
  `TimelineTicket.slipping: Boolean` (slack < 0).

- [ ] **Step 1: Write the failing test**

Create `TimelineLateTest.kt`. The four corners are the point — a field that is only ever
asserted true proves nothing:

```kotlin
package dev.kanso.service

import dev.kanso.PostgresTest
import org.springframework.transaction.annotation.Transactional
import kotlin.test.Test
import kotlin.test.assertEquals
import kotlin.test.assertFalse
import kotlin.test.assertTrue

/**
 * `late` is a fact about one ticket and `slipping` is a forecast about a graph, and this
 * file exists because for two releases they were the same field under the wrong name.
 *
 * `bar-style.ts` announced negative slack as "overdue", so a screen reader said a ticket was
 * late when its due date was three weeks out. The tests below are the four corners of the
 * fact; `TimelineDependencyTest` already owns the forecast and keeps its assertions, with
 * only the field they read renamed.
 */
@Transactional
class TimelineLateTest : PostgresTest() {

	// Autowire TimelineService, TicketService, TeamService, TeamRepository, UserRepository
	// and PasswordEncoder, following `CustomFieldTest`'s helpers exactly — an admin, a team
	// with the admin as a member, and a `ticketIn(teamId)`.

	@Test
	fun `a due date in the past on open work is late`() { /* assert true */ }

	@Test
	fun `a completed ticket is never late, however old its due date`() { /* assert false */ }

	@Test
	fun `a canceled ticket is never late`() { /* assert false */ }

	@Test
	fun `a due date in the future is not late`() { /* assert false */ }

	@Test
	fun `a ticket with no due date is never late`() { /* assert false */ }

	@Test
	fun `today is not yet past`() {
		// The boundary somebody will eventually get wrong. A ticket due today is not late:
		// the day is not over, and a badge that appears at midnight local time on the due
		// date itself would be wrong for every reader in a different zone.
	}
}
```

Fill each body following `CustomFieldTest`'s helper shape. **Do not leave the bodies as
comments** — a test that asserts nothing passes.

- [ ] **Step 2: Run it to watch it fail**

```bash
cd apps/api && ./gradlew test --tests 'dev.kanso.service.TimelineLateTest'
```

- [ ] **Step 3: Split the field**

In `TimelineService`, `TimelineTicket` gains `slipping` and `late` changes meaning:

```kotlin
	/**
	 * The due date has passed and nobody has finished or cancelled it. A fact about this
	 * ticket alone — no graph, no projection — which is exactly why it is the one a filter
	 * can be built on and the one a list row can print without loading a timeline.
	 */
	val late: Boolean,

	/**
	 * The critical path says this will overrun: slack is negative.
	 *
	 * This is what `late` used to be, and the rename is the whole of `KAN-9x`. A forecast
	 * and a fact are different sentences and the screen reader was saying the wrong one —
	 * `bar-style.ts` announced this state as "overdue" for tickets due weeks out.
	 */
	val slipping: Boolean,
```

and at the assembly site:

```kotlin
					// Resolved against the ticket's *category*, not its status key: a team
					// may call finished work anything, and `KAN-90` is why nothing here may
					// name a literal status. `statusCategories.categoryOf` is the one road.
					late = isLate(ticket, today),
					slipping = minutes != null && minutes < 0L,
```

with

```kotlin
	/**
	 * `today` is passed in rather than read here, so the boundary is testable and so every
	 * ticket in one response is judged against one day. Computing it per ticket would let a
	 * response straddle midnight and disagree with itself.
	 *
	 * A ticket due *today* is not late: the day is not over. The comparison is on the civil
	 * day, never on the instant, for `KansoInstant`'s reason — a due date with `hasTime`
	 * false names a day, and converting it to a moment would make the badge appear at a
	 * different hour for every reader.
	 */
	private fun isLate(ticket: Ticket, today: LocalDate): Boolean {
		val due = ticket.due ?: return false
		if (due.at.toLocalDate() >= today) return false
		val category = statusCategories.categoryOf(ticket.teamId, ticket.status)
		return category != StatusCategory.COMPLETED && category != StatusCategory.CANCELED
	}
```

Check `TimelineService`'s existing dependencies before adding `StatusCategories` — it may
already hold one. If it does not, injecting it is the right move rather than reading the
status key directly, and the comment above says why.

- [ ] **Step 4: Rename on the web side, names only**

In `bar-style.ts`: `BarState` becomes `"normal" | "critical" | "slipping" | "late"`,
`LATE_STYLE` keeps its hatching but is renamed `SLIPPING_STYLE`, a new `LATE_STYLE` is added,
and `barAccessibleName` says **`overdue`** for `late` and **`projected to slip`** for
`slipping`. `row.tsx` picks in this order:

```tsx
      // Late first, then slipping, then critical. A fact beats a forecast: a ticket whose
      // date has already passed is not "projected" to do anything, and drawing the
      // prediction over the event would be the screen preferring its arithmetic to what
      // happened.
      state={
        ticket.late
          ? "late"
          : ticket.slipping
            ? "slipping"
            : ticket.critical
              ? "critical"
              : "normal"
      }
```

- [ ] **Step 5: Run both suites**

```bash
cd apps/api && ./gradlew test
cd ../web && pnpm test && pnpm build
```

`TimelineDependencyTest` will fail on the renamed field. **Rename what it reads; do not
change what it asserts** — those assertions are the forecast's coverage and they stay.

- [ ] **Step 6: Commit**

```bash
git commit -m "fix(api): late is a fact, slipping is a forecast

TimelineService computed late from negative slack while bar-style announced it
as \"overdue\", so a screen reader said a ticket was late when its due date was
three weeks away. Two states, two names, and a bar shows the fact first.

Nothing outside Kanso reads this field — no MCP tool, no webhook, no Notion
mapping — so it is a rename rather than a deprecation, and worth doing before
chantier A puts an agent in front of these shapes.

Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>"
```

---

## Task 2: The filter learns the fact

**Files:**
- Modify: `service/TicketFilterVocabulary.kt`, `repo/TicketQueryRepository.kt`
- Test: `apps/api/src/test/kotlin/dev/kanso/repo/TicketFilterTest.kt` (extend)

**Before writing:** read `TicketFilterVocabulary.SERVED` and copy how `unassigned` and
`unestimated` are spelled and threaded. **`late` is a bare key like those two, not an `is:`
prefix** — that vocabulary has no prefixes, and inventing one for a single key would be a
second grammar for readers of the first.

- [ ] **Step 1** Write a failing test: a ticket due yesterday and open matches `late=true`;
      the same ticket moved to a `completed`-category status stops matching. Assert through
      the repository, not the service, following the file's existing shape.
- [ ] **Step 2** Run it, watch it fail.
- [ ] **Step 3** Add `"late"` to `SERVED` with a comment saying what it means and that the
      comparison is on the civil day. Add the predicate in `TicketQueryRepository`, joining
      `team_statuses` for the category the same way the existing `category` key does —
      **never a literal status key**, which is `KAN-90`'s rule.
- [ ] **Step 4** Run it, watch it pass. Then `./gradlew test` whole.
- [ ] **Step 5** Commit.

---

## Task 3: One list, paged and sorted

**Files:**
- Modify: `service/TimelineService.kt`, `api/TimelineController.kt`
- Test: `apps/api/src/test/kotlin/dev/kanso/service/TimelineColumnTest.kt`

**Interfaces:**
- `TimelineView.unscheduled` is **removed**. `TimelineView.tickets` carries every ticket in
  scope, dated or not.
- `GET /api/timeline` gains `sort` (`start` | `priority` | `due`, default `start`),
  `page` (0-based), `pageSize`, and `hideCompleted` (default `false`).
- `TimelineView` gains `hasMore: Boolean`.

- [ ] **Step 1: Write the failing test**

Assert four things, each of which is a way this can go wrong quietly:

1. A ticket with no dates is in `tickets` and has `start == null && due == null`.
2. `unscheduled` no longer exists (a compile error is the assertion).
3. **A project group is not split across a page boundary in a way that loses its heading** —
   fetch page 2 and assert every ticket on it can still name its project.
4. **The sort is stable across pages**: the last id of page 1 never reappears on page 2.

Number 4 is the one that bites. An unstable sort with a `LIMIT/OFFSET` silently duplicates
and drops rows, and it looks like a caching bug for a week.

- [ ] **Step 2** Run it, watch it fail.

- [ ] **Step 3: Rewrite the scope query**

Drop the `unscheduled` term entirely. Widen the `own` query to include undated tickets, add
`hideCompleted` as a category filter, and give the sort a **deterministic tiebreaker**:

```kotlin
		// Every sort ends with the id, and that is not decoration: `LIMIT`/`OFFSET` over a
		// non-unique ordering lets two rows swap between one page and the next, so a row is
		// served twice and another never. It reads as a caching bug and it is not one.
		//
		// Undated rows sort last within their group rather than first. A null is not an
		// early date — it is the absence of one — and hoisting them to the top would put
		// everything nobody has planned above everything somebody has.
```

Keep `SCOPE_LIMIT` for the **chart's** closure. The page size bounds the column. Update
`TimelineService`'s "drawn, not paged" header: the sentence stays true of the chart and is
now false of the column, and the header must say both rather than being quietly deleted.

- [ ] **Step 4** Run it, watch it pass, then `./gradlew test` whole.
- [ ] **Step 5** Commit.

---

## Task 4: The rows, as a pure function

**Files:**
- Create: `apps/web/src/components/timeline/rows.ts`
- Create: `apps/web/src/components/timeline/rows.test.ts`

**Interfaces:**
- `type Row = { kind: "team"; team: … } | { kind: "project"; project: … } | { kind: "ticket"; ticket: … }`
- `buildRows(view: TimelineData): Row[]`

Lifted out of `view.tsx`'s `useMemo` so the grouping rule can be a table of inputs rather
than a rendered component — the same reason `template-fill.ts` and `PrLinkParser` are pure.

- [ ] **Step 1: Write the failing test**

```typescript
it("draws no team heading when the scope is one team", () => { /* … */ });
it("draws a team heading per team when the scope spans two", () => { /* … */ });
it("keeps project-less tickets unheaded, at the end of their own team", () => { /* … */ });
it("keeps a ticket whose project the response did not carry", () => {
  // The existing orphan rule. Falling out of the grouping would drop the ticket from the
  // chart entirely, which is worse than an unheaded row — view.tsx already says so.
});
it("puts undated rows after dated ones inside a group", () => { /* … */ });
```

- [ ] **Step 2** Run, watch it fail.
- [ ] **Step 3** Write `buildRows`, moving the existing logic across unchanged and adding
      the team level. The team-heading rule: **count distinct `teamKey` across
      `view.tickets`; one means no headings.** Put `StatusCategory.label`'s argument in the
      comment — a heading that never distinguishes anything is a heading nobody reads.
- [ ] **Step 4** Run, watch it pass.
- [ ] **Step 5** Commit.

---

## Task 5: The column replaces the tray

**Files:**
- Create: `components/timeline/column.tsx`
- Delete: `components/timeline/tray.tsx`
- Modify: `components/timeline/view.tsx`, `components/timeline/row.tsx`

- [ ] **Step 1** Delete `tray.tsx` and its import. Run `pnpm test` and read every failure:
      each one is a thing the tray was doing that something now has to do. Write them down
      before fixing any of them.
- [ ] **Step 2** `row.tsx`: a ticket with `start == null && due == null` renders its name and
      **no bar**. Not a placeholder, not a ghost at today — the spec is explicit, and a bar
      is a claim about days.
- [ ] **Step 3** `column.tsx`: the three row kinds, indented by level, with the sort control
      and the `Hide completed` toggle above it. The toggle **starts off**; a comment says it
      is view state rather than a preference and why.
- [ ] **Step 4** `view.tsx`: render the column, wire the virtualiser to request the next page
      near the end. Keep `--tl-names`, `--tl-axis` and `--tl-chart` set exactly where they
      are — `grid.tsx` and `arrows.tsx` both read them and a moved declaration silently
      shifts every arrow.
- [ ] **Step 5** Drag-onto-a-day from a row's empty lane. The tray's `onDragMove`/`onDrop`
      logic moves here rather than being rewritten.
- [ ] **Step 6** `pnpm test && pnpm build`, then commit.

---

## Task 6: Today, and the way back

**Files:** create `components/timeline/today-button.tsx`; modify `view.tsx`

- [ ] **Step 1** Write the failing Vitest for the disabled rule: given the scroll window and
      today's x, the button is disabled exactly when today's rule is already in view.
- [ ] **Step 2** Run, watch it fail.
- [ ] **Step 3** Implement. **Disabled, never hidden** — a control that vanishes when
      satisfied is one people stop looking for. `grid.tsx`'s `today()` is the only source of
      the day; this task adds a scroll, not a date.
- [ ] **Step 4** Run, commit.

---

## Task 7: An empty chart is still a chart

**Files:** modify `view.tsx`

- [ ] **Step 1** Failing Vitest: with zero rows, the grid and the axis still render.
- [ ] **Step 2** Move the `rows.length === 0` sentence into the empty column and let the
      chart draw at full size regardless. Its meaning has changed — the column is empty only
      when the *scope* is, not when nothing has been scheduled — so the sentence changes too.
- [ ] **Step 3** Run, commit.

---

## Task 8: End to end

**Files:** create `e2e/32-timeline-column.spec.ts` (**`e2e/`, not `e2e/tests/`**)

Bring the stack up with the four variables above. Two scenarios:

1. A ticket with no dates is a row in the column with no bar; drag it onto a day and it
   gains one **without changing place in the list**.
2. Scroll away from today, press `Today`, assert the rule is in view and the button is
   disabled afterwards.

Then `docker compose -p kanso_e2e down`.

---

## Task 9: The whole thing, once

- [ ] `cd apps/api && ./gradlew test` — expect `CaddyRoutingTableTest`, `ReadOnlySeatLeakTest`
      and `UnguardedWriteTest` green; the new query parameters add no mapping, so the routing
      table needs no edit.
- [ ] `cd apps/web && pnpm test && pnpm build`
- [ ] Confirm **no migration** was added. If one appeared, it is scope creep.
- [ ] Commit `apps/web/AGENTS.md` if `next dev` regenerated it.
- [ ] Open the pull request. Lead with the `late` rename — it is the wire change, and a
      reviewer should meet it before the layout.

---

## Self-review against the spec

| Spec section | Task |
|---|---|
| The tray dissolves | 5 |
| Two levels, and when the first appears | 4 |
| The column is paged | 3, 5 |
| Sorting | 3, 5 |
| A fact and a forecast | 1 |
| Where the badge shows | 1 (timeline), 2 (filter); the list-row pill rides with task 2 |
| Today, and the way back | 6 |
| An empty chart is still a chart | 7 |
| What does not move (no migration, no mirror, no Caddyfile) | 9 asserts it |
| Testing | 1–8 |
| Deferred | out of scope by design |

**Where this plan is deliberately less prescriptive than the last one:** tasks 5 and 6 are
component work in files carrying unusually dense argument, and the surrounding conventions
beat anything written here. Task 5 step 1 — delete the tray and *read the failures* before
fixing them — is the method, not a shortcut: the compiler enumerates what the tray was
doing more reliably than this plan can.

**One thing to verify before task 1:** whether `TimelineService` already holds a
`StatusCategories`. If not, inject it rather than comparing status keys — `KAN-90`'s rule is
that nothing outside that class may name a literal status.
