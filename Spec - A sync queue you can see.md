# A sync queue you can see

*2026-09-25*

On the homelab instance the Notion mirror sat on 51 pending jobs for days and said
nothing. Every one of them was deferred by `NotionOutboundHandler.classify` with the same
reason — `No Notion database registered for 'teams' — run the bootstrap first` — written
into `outbound_jobs.last_error` every thirty seconds, and read by nobody. The worker logs
a deferral at `debug`. The sidebar said `Notion: not bootstrapped · 51 queued`, which is
true and explains nothing. `/api/admin/sync/detail` lists failed jobs only, and a deferred
job is never failed: it is refunded its attempt and goes back to `pending` forever.

Once the bootstrap ran, the opposite failure arrived: 28 projects refused by Notion with a
validation error, and the inbox showed Notion's full answer — twenty-one lines of
`body.properties.Start.title should be defined, instead was undefined` — as the row's
detail.

So there are two problems. The queue's state lives in a column no screen reads, and the
one error text that does reach a screen is unreadable. This spec fixes both, and makes
the sidebar's summary say how far along the queue is.

## What ships

- **A `Sync queue` section in settings**, for owners and admins. It is read-only and
  lists what is waiting, what is being pushed, and what failed, each with its reason.
- **`GET /api/admin/sync/queue`**, the route that section reads.
- **`readableError`**, one summary line for a push error, with the raw text behind a
  disclosure. It is used in the inbox row and in the queue section.
- **A progress bar under the sidebar's sync summary.** It covers the wave in progress
  and disappears when the queue is empty.
- **A sidebar footer that does not scroll**, holding that summary and its bar.

## What does not

**Acting on one job.** No per-job retry, discard or "push now". The question today was
*why is nothing moving*, and reading answers it. Writing to the queue job by job is a
second surface to keep safe — a discarded job is a change that never reaches Notion — and
it can be added later without changing anything here. The one write that exists, `Retry
failed` (`POST /api/admin/sync/retry-failed`), moves onto this screen unchanged.

**History.** `done` rows are not listed, counted over time, or kept longer than they are
today. A throughput chart would need them aggregated, which is a retention decision this
spec has no reason to make.

**Louder logs.** Moving repeated deferrals to `warn` is still worth doing, and it is its
own change. It would make an operator reading `kubectl logs` notice a stuck queue. This
spec makes the instance's owner notice it without a terminal, which is the audience that
actually got stuck.

**Rewording on the server.** `last_error` keeps Notion's words verbatim, as it does
today. It is the only record of what the far side said, and a summary written at store
time would be a guess nobody could check afterwards.

**Other destinations on the new screen.** The route and the section are Notion's.
Webhooks already have their own delivery journal. GitHub has no handler yet.

---

## The decisions this rests on

### A new route rather than a wider `detail`

`/api/admin/sync/detail` is read once, when the connections card opens. It carries the
mirror's database ids and the first fifty failures. The queue section polls every five
seconds while it is open. Folding fifty pending rows and a join into `detail` would make
the connections card pay for a screen it does not draw, and would put the poll on a route
built to be read once.

`GET /api/admin/sync/queue` sits beside `detail` in `SyncAdminController`, behind the same
`requireInstanceAdmin()` and for the same reason: an error string is Notion talking about
a page by title, and it is the configurator's to read. It answers:

```
{
  counts:  { pending, running, failed },          // countsByStatus, whole queue
  queued:  [ QueuedJob ],                         // pending + running, first 50
  failed:  [ QueuedJob ]                          // failed, first 50
}

QueuedJob {
  id, entity, entityId, label?, operation,
  status: "pending" | "running",                  // "failed" in the failed list
  attempts, nextAttemptAt?, error?
}
```

`counts` comes from `countsByStatus` and not from the lists, for the reason
`SyncSummaryResponse` gives: the lists are capped, and a count has to stay true past
fifty.

### `findQueued` lists the queue in the order the worker drains it

`OutboundJobRepository.findQueued(destination, limit)` selects `status IN ('pending',
'running')`, ordered `status = 'running' DESC, priority, next_attempt_at, id`. That puts
running jobs first, then the rest in exactly `claimBatch`'s order, so the top of the list
is what moves next. It returns `next_attempt_at` and `status`. `OutboundJob` carries
neither, because the worker never needs them, so the listing gets its own row type rather
than widening the one the worker claims with.

`label` is a `LEFT JOIN` per entity type in the same statement:

- `tickets.title` for a ticket,
- `projects.name` for a project,
- `teams.name` for a team,
- `notion_docs.title` for a doc.

It is null when the row is gone, which is exactly the case of a `delete` job. The screen
then shows the type and a short id. One statement rather than four lookups, because the
list is fifty rows on a five-second poll.

`findFailed` stays as it is for `detail`. The queue route reads failed rows through the
same listing shape, so both lists render with one component.

### What a row says

| status | when | line |
|---|---|---|
| `running` | — | **Pushing** |
| `pending` | due now, or not yet tried | **Waiting** · summary if there is an error |
| `pending` | error, `next_attempt_at` in the future | **Retry in 12 s** · summary |
| `failed` | — | **Failed after 8 attempts** · summary |

A deferral refunds its attempt, so a job deferred forever shows `attempts = 0` with an
error. That combination is exactly the stuck mirror this spec starts from, and the reason
column is what names it.

### `readableError` summarises, and never replaces

This is a pure function in `apps/web/src/lib/sync-error.ts`, `readableError(raw) →
{ summary, detail }`:

- **A Notion validation error** — `Notion API 400 (validation_error)` followed by
  `body.properties.<Name>.…` lines — becomes `Notion refused the page: Start is invalid`.
  The names are the distinct `<Name>`s in order of appearance, at most three.
  - Notion reports every branch of its union that failed, so a property that was fine can
    appear after the one that was not. Order of appearance is the only signal it gives,
    and the first name has been the culprit in every case seen.
- **Anything else** becomes its first line, cut at 160 characters.
- **`detail`** is always the raw text, shown under a `Details` disclosure in monospace.

`components/inbox/copy.ts` stops handing `payload.error` straight to `detail` and goes
through this. The row clamps the summary to two lines, which is what the comment above it
already claims it does.

### The progress bar is the wave in progress, remembered by the client

`remaining = pending + running`, from the `/api/admin/sync` summary every member's shell
already polls. A hook, `useSyncWave(remaining)`, remembers the largest `remaining` it has
seen since the last time it read zero, and returns `(peak − remaining) / peak`:

- A bootstrap of 51 starts the bar at 0 and fills it to 51/51.
- When the queue empties the bar unmounts.
- The next non-zero reading opens a new wave with a new peak.
- If `remaining` rises mid-wave — somebody edits while it drains — the peak rises with
  it, and the bar steps back rather than lying.

This needs no server state. The costs are accepted:

- A reload mid-wave restarts the bar from what is left.
- Two tabs can disagree.

A server-side wave would need a rule for what opens one and a row to keep it in, for a bar
that is decoration on a correct count. The count beside it stays authoritative.

While `remaining > 0` the summary polls every three seconds instead of ten. At ten, a
fifty-job wave that Notion's rate limit drains in about twenty seconds would move in two
jumps.

### The sidebar footer is outside the scroll

Today the whole `<aside>` in `components/sidebar.tsx` is the scroll container. The sync
line sits at the end of a `mt-auto` block, so on a short window it scrolls away with the
navigation.

The aside becomes two children:

- a `flex-1 overflow-y-auto` region holding everything that is there now;
- a footer holding the sync summary and its bar.

The onboarding checklist and the `Show archived` toggle stay in the scrolling region. They
are things you act on once, not a status you glance at.

The summary becomes a component, `SyncStatus`, rather than the string `mirrorSummary`
that `app-shell.tsx` builds today. The mobile drawer draws the same component, so the two
places cannot drift. For an admin the component links to the queue section; for a member
it is text, since the section is not theirs to open.

The inbox's `See the queue` goes to `/settings?section=sync-queue` instead of
`/settings`. The failed-jobs list in the connections card is replaced by a count and a
link to the same section, so the failures have one home.

## Testing

**API**
- `findQueued`: running before pending; pending in `claimBatch` order; labels resolved
  per type; null label for a deleted entity.
- The route: a member is refused with 403; `counts` stays true past the list's cap.

**Web (Vitest)**
- `readableError`: the homelab's actual 400 gives `Start` first; a single-line error;
  the 160-character cut; an empty or null input.
- `useSyncWave`: rise, drain, unmount at zero, a new wave, a mid-wave rise.
- `SyncStatus`: no bar at zero; a link for an admin, plain text for a member.
- The queue section: each row state in the table above.
