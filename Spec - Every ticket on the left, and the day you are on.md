# Every ticket on the left, and the day you are on

Open the timeline today and the first thing on the screen is a heap. `view.tsx` renders
`<TimelineTray items={view?.unscheduled ?? []} />` above the chart, outside the scroller,
and that tray holds **every ticket with no dates** as chips, in whatever order the response
happened to carry them. Underneath it, the chart lists only the work somebody has already
scheduled.

So the screen is split in two by a property nobody planning work cares about. *Has dates*
is not a category of work — it is a thing that has or has not been done to a ticket yet, and
putting it on the vertical axis means the list you read is never the list you are planning.
A ticket moves from the heap to the chart the moment you give it a day, and leaves no gap
behind where it used to be.

This spec dissolves the tray. **Every ticket in scope becomes a row in the left column**,
grouped, sorted and scrolled like any other list in Kanso, and a row without dates simply
has nothing drawn beside it. Four consequences follow, and they are the rest of the work.

The premise, stated once: **the left column is a list, and the chart is a drawing of the
part of that list which has dates.** Today it is the reverse — the chart is the list, and
everything else is in a tray.

## What this is not

- **A rewrite of the engine.** `timeline-geometry.ts`, `arrows.tsx`, `Cascade`,
  `CriticalPath` and the drag and resize gestures on a bar are not touched. They work, they
  are tested, and none of them has an opinion about what order the rows are in.
- **A new way to schedule.** Drag-onto-a-day already exists and keeps working; it simply
  starts from a row in the column instead of a chip in a tray.
- **Manual row ordering.** Notion lets you drag a row up. That needs a stored position per
  ticket per view, a migration, and an answer for what happens when two people drag at once.
  Three sorts are offered instead, and none of them is a stored decision.
- **A filter language on the timeline.** The column shows the scope the timeline already
  resolves. Wiring `filter-query` into this screen is its own ticket.
- **A second definition of late.** See *A fact and a forecast* — this spec ends the one
  that is already here.

---

## Read this first

Five facts in the repository decide most of what follows.

**1. The rows are already grouped by project.** `view.tsx` builds a heading row per project,
its scheduled tickets under it, and everything else — no project, or an archived one — as
unheaded rows at the end. That structure stays; it gains a level above it and a great many
more rows inside it.

**2. The rows are already virtualised.** `view.tsx` runs a virtualiser over `rows`, keyed by
`rowKey`, and `arrows.tsx` was deliberately written to survive it. A left column of two
thousand rows is not a rendering problem. It is a *fetching* problem, which is fact 4.

**3. Today is already drawn.** `grid.tsx` draws the rule at `today()`, and the comment beside
it is the load-bearing one: it is the reader's **local civil day**, not
`toISOString().slice(0, 10)`, which west of Greenwich would put the rule one column right.
What is missing is not the line. It is the way back to it.

**4. `TimelineService` caps, and says so.** `SCOPE_LIMIT` bounds `own` and `shared`
independently and sets `truncated`, which the client draws as a warning. Its header says a
timeline is *"drawn, not paged: there is no next page gesture on a Gantt"*. That sentence is
true of the chart and is about to stop being true of the column.

**5. `late` does not mean late.** `TimelineService` computes
`late = minutes != null && minutes < 0L` — negative slack, which is the critical path saying
this ticket will overrun. `bar-style.ts` then gives that state the accessible name
**`overdue`**. A screen reader therefore announces "overdue" for a ticket whose due date is
three weeks away. This is the one outright defect this spec fixes rather than designs around.

---

## The tray dissolves

`TimelineTray` is deleted, and `view.unscheduled` stops being a separate list on the wire.
Every ticket the scope resolves — dated or not — is a row.

A row with no dates draws nothing in the chart. Not a placeholder, not a ghost bar at today,
not a zero-width tick: **nothing**, because a bar is a claim about days and Kanso does not
invent one. The row is still selectable, still carries `p` and `d`, and is still a drop
target in the sense that dragging it onto a day schedules it — which is the tray's one good
idea, kept.

The gesture that used to be *"drag a chip from the tray onto a day"* becomes *"drag a row's
empty lane onto a day"*, which is the same gesture with the source in the place you were
already looking.

## Two levels, and when the first one appears

Rows group **team → project → ticket**. The project level exists today; the team level is
new.

**The team heading appears only when the scope spans more than one team.** On a team's own
timeline it would repeat that team's name against every row, say nothing, and cost a level
of indentation to say it. On the global chart it is the only thing that tells two `KAN-1`s
apart. This is the rule `StatusCategory.label` already follows — a bucket header prints its
category's word only when the scope spans two vocabularies — and it is the same judgement
for the same reason.

Project-less tickets keep their current answer: an unheaded group at the end of their team,
never a fabricated "No project" that would read as a project.

## The column is paged, and that reverses a decision

Including completed tickets is what forces this. On the instance where Kanso's own roadmap
lives, 89 of 95 tickets are done: a column showing everything is a column that is 94 %
history, and `SCOPE_LIMIT` — which today is never reached, because only *dated, open* work
gets near it — becomes the ordinary case rather than the warning case.

So: **the left column gets its own paged query, and fills as it scrolls.** The virtualiser
that already exists asks for the next page when it approaches the end of what it holds.

This contradicts `TimelineService`'s header, and the contradiction is deliberate and belongs
in the header rather than in a commit message. What that sentence got right is that **a
chart** cannot be paged — a Gantt with a "next page" button is a drawing with a hole in it,
and the eye cannot integrate two pages of a shape. What it did not anticipate is a *list*
beside the chart, and a list is the one thing on a screen that pages naturally, because
scrolling is already how you read one.

Two things stay exactly as they are, and both matter:

- **The dependency closure is still uncapped.** `graphTickets` is the set `CriticalPath`
  computes slack over. Capping it would drop the far end of an arrow out from under a chain
  still using it, and the orphaned ticket would report *wrong* slack rather than honestly
  incomplete slack. `truncated` cannot see that term today and still cannot.
- **The chart still draws what it is given.** Paging fetches rows; a bar appears when its
  row does. No page boundary is ever visible as a gap in the drawing, because the drawing is
  of rows, and the rows arrive in order.

**A `Hide completed` toggle sits above the column, and it starts off.** Showing everything
is the decision this spec implements, and the toggle is what stops that decision becoming a
complaint six weeks later — a gesture instead of a ticket. It is view state and not a stored
preference: a preference means a column, a `CHECK` and a migration for a switch somebody
flips twice a week, and `V28`'s vocabulary is for things that describe a person rather than
a glance.

## Sorting

Three orders, applied **inside each project group**, never across groups — the grouping is
the outer structure and a sort that broke it would produce a list with no headings that mean
anything.

- **Start date.** The natural order of a timeline: rows descend as time advances. Undated
  rows sort last within their group, because they have nothing to sort on, and are not
  hoisted to the top as a `null`-is-smallest accident.
- **Priority.** Urgent first, whatever its dates, which is what a planning session reads.
- **Due date.** Soonest first — the order that pairs with the badge this spec also lands.

No manual order. It is the thing Notion has that this does not, and it costs a position
column, a migration, and a concurrency answer for two people dragging the same row. It is
listed under *Deferred* with what it would take.

Sorting happens **on the server**, because the column is paged: a client that sorted its own
page would produce an order that changed every time another page arrived.

## A fact and a forecast

`late` currently means negative slack and is announced as `overdue`. It becomes two things
with two names.

**`late` is a fact: the due date has passed and the ticket's status category is neither
`completed` nor `canceled`.** One definition, for the badge on a list row, the filter, the
row in this column and the bar in the chart. It is computable from the ticket alone — no
graph, no projection — which is exactly why it is the one a filter can be built on.

**`slipping` is a forecast: slack is negative.** It keeps the hatched style it has today,
keeps `critical` beside it, and gets the accessible name it should always have had —
*projected to slip*, not *overdue*.

A ticket can be both, and a bar shows `late` first. **A fact beats a forecast**: a ticket
whose date has already passed is not "projected" to do anything, and drawing the prediction
over the event would be the screen preferring its own arithmetic to what happened.

The rename reaches `TimelineTicket.late` on the wire. Nothing outside Kanso reads that field
today — it arrived with the timeline and has no MCP tool, no webhook and no Notion mapping —
so this is a rename rather than a deprecation, and it is worth doing now precisely because
chantier A is about to put an agent in front of these shapes.

### Where the badge shows

- **The list row and the ticket page**: a small `Overdue` pill beside the due date. Not a
  colour on the date alone, which a colour-blind reader and a monochrome print both lose.
- **The timeline row**: an `Overdue` pill on the row's name, and **nothing on the bar**.

  This section said the opposite when it was written — that the bar took the late treatment
  and the name got no second marker, on the argument that two markers for one fact is how a
  screen teaches people to stop reading either. That argument is still right and it was
  applied to the wrong pair.

  What it missed is that the bar already had a state to say, and only one slot to say it in.
  `late` outranks `critical` there, and the moment `late` stopped meaning "slack is
  negative" and started meaning "the deadline has gone by", it went from rare to ordinary:
  on an instance with any history nearly every bar reads late, and criticality — the thing
  the chart exists to show — is invisible behind it. The e2e suite demonstrated it by
  breaking, with a scenario that had quietly stopped measuring criticality and started
  measuring the calendar.

  So the two facts get two places. The **bar** says what the schedule is doing: slipping,
  critical, or neither. The **name** says whether a deadline has passed. Neither hides the
  other, and no bar state is announced as `overdue` any more — which was the original defect
  and is now guarded by a test that walks every state.
- **The filter**: a `late` key in `TicketFilterVocabulary.SERVED`, spelled like
  `unassigned` and `unestimated` beside it rather than as an `is:` prefix — that vocabulary
  has no prefixes and inventing one for a single key would be a second grammar. A saved
  view can then hold it and the board can group by it like anything else.

Nothing is drawn for a ticket with no due date. "Not late" and "has no deadline" are
different, and the second gets no mark at all rather than a green one.

## Today, and the way back to it

A **`Today`** button in the timeline's toolbar scrolls the chart so today's rule is in view.
It is disabled when the rule is already on screen, rather than hidden — a control that
vanishes when satisfied is a control people stop looking for.

The rule itself keeps `grid.tsx`'s local-civil-day reading, untouched. This spec adds a
scroll, not a date.

## An empty chart is still a chart

`rows.length === 0` currently replaces the drawing with the sentence *"Nothing scheduled here
yet — drag a ticket onto a day."* With the tray dissolved this case changes meaning: the
column is empty only when the **scope** is empty, not when nothing has been scheduled.

So the grid, the axis and today's rule are drawn at full size regardless, and the sentence
moves into the empty column where it belongs. A timeline that collapses when it has nothing
to show gives you nowhere to drop the first ticket, which is the one moment you most need a
day under the pointer.

---

## What does not move

- **No migration.** Nothing here is stored. `late` and `slipping` are derived per request,
  the sort is a query parameter, the toggle is view state. A feature of this size with no
  `V<n+1>` is worth saying out loud, because the reflex is to look for one.
- **No Notion mirror, no webhook, no activity row.** Nothing here is a change to work; it is
  a change to how work is read.
- **`docker/Caddyfile` is untouched** — every route stays under `/api`.
- **The cascade and the critical path are untouched.** `slipping` is the same number
  `late` was; only its name and the word a screen reader says have changed.

## Testing

**Kotlin.** `late` against the four corners: due passed and open, due passed and completed,
due passed and canceled, due in the future. A ticket with no due date is never late.
`slipping` still answers what `late` used to, proven by keeping the existing assertions and
renaming only the field they read. Paging: a page boundary in the middle of a project group
keeps the group's heading correct, and the sort is stable across pages.

**Vitest.** The grouping rule — team headings appear for a two-team scope and not for a
one-team scope — as a pure function over rows, which is the shape `row.test.ts` already has.
The `Today` button's disabled state as a function of the scroll window.

**Playwright**, `32-timeline-column.spec.ts`: a ticket with no dates is a row in the column
and has no bar; dragging it onto a day gives it one and the row does not move to a different
place in the list. Then: scroll away from today, press `Today`, and assert the rule is back
in view.

## Deferred, deliberately

- **Manual row order.** A `position` per ticket per view, a migration, and a rule for
  concurrent drags. Worth doing when somebody asks for it twice.
- **The filter language on this screen.** `filter-query` exists and this screen does not
  speak it. Wiring it in would make the column and the list one thing, which is right, and
  is a chantier rather than a section.
- **Grouping by anything but team and project.** By assignee is the obvious next one, and
  it needs an answer for a ticket with two of them that this spec does not owe.
- **Collapsing a group.** Obvious, cheap, and out of scope only because it is one more piece
  of view state to test against a paged column, and it can land the day after.
