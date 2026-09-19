# The form a ticket arrives in

Three people report the same defect and Kanso receives three different tickets. One is a
title and nothing else. One has the reproduction but no expected behaviour. One has both,
plus a priority somebody guessed at because the field was there. The information that was
missing is never missed at the moment of writing — it is missed a week later, by whoever
picks the ticket up, and by then the person who knew has moved on.

A template is the answer every tracker has arrived at, and it is worth being precise about
*which* answer this is. It is not a form that refuses to submit until it is complete. It is
**a shape the composer starts in**: a title already begun, a description with its headings
written, a priority already chosen, a label already on. Everything still editable, nothing
enforced.

The premise this whole design rests on is one sentence already written in the repository,
in [`creation-seed.ts`](https://github.com/Tykok/Kanso/blob/main/apps/web/src/lib/creation-seed.ts):

> Every value here is a *suggestion*: the dialogs pre-fill it and leave the field editable.

A template is that, larger. It is not a new mechanism — it is a bigger seed for one that
already exists. Reading this spec as anything more ambitious is reading it wrong.

## What this is not

- **A required form.** Nothing here refuses a ticket. A team that wants to *oblige* its
  members to go through a template is asking for a different thing, it is asked for
  below under *Deferred*, and the schema here leaves room for it — but this spec ships
  no gate, and no screen that can refuse a creation.

- **A second custom-field system.** A template pre-fills *the fields that already exist*.
  It invents no storage on the ticket, adds no column, and a ticket created from a
  template is indistinguishable afterwards from one typed by hand. That last property is
  deliberate and load-bearing: the day a ticket remembers which template made it, somebody
  will filter on it, and the template becomes a taxonomy nobody agreed to maintain.

- **`doc_templates` again.** `V9` seeds three document templates and gives them no writer,
  on the argument that *"there is no screen that makes a fourth, and inventing a writer for
  one would be inventing the screen too"*. That argument is correct about documents and
  does not survive here: the four templates Kanso ships are a starting point, and a team
  whose bug reports need a *Rollback plan* heading has to be able to add it. So this
  catalogue is editable, at both levels, and the editing screen is part of the work rather
  than a thing avoided.

- **Applied to anything that exists.** A template touches the composer and nothing else.
  No ticket is rewritten, no board changes shape, and turning the feature off would leave
  no trace in the data.

- **Mirrored to Notion.** A template is not work. See *What does not move*.

---

## Read this first

Six facts in the repository decide most of what follows.

**1. Labels, custom fields and statuses are team-scoped.** `labels.team_id` since `V8`,
`custom_fields.team_id` since `V35`, `team_statuses` since `V41`. There is no such thing
as a label `bug` in the abstract; there is a label `bug` belonging to the Product team,
and a different row belonging to Support. This is the single fact that makes an
instance-level template hard, and *Resolution* below is the whole of the answer.

**2. `V35` argues against instance scope, and the argument is right — about fields.** Its
header says it plainly:

> Kanso has exactly one authority boundary — the team, as `TicketAccess` enforces it — and
> an instance-wide field would be an object with no owner: anybody who may write anywhere
> could add a column to everybody's board.

This spec introduces an instance-scoped object anyway, and *Two levels* below owes that
paragraph an answer rather than a shrug.

**3. An instance admin already passes the team guard.** `TicketAccess.mayEditTeam` returns
true for `canConfigureInstance`, so *"a Kanso admin may add templates at any level"* needs
no new rule — it is what `requireTeam` already does. The read-only seat is refused by
`requireSeatThatWrites` for the same free reason.

**4. A template is a literal.** `V9` put a document template's blocks in one `jsonb` column
rather than a `doc_template_blocks` table, on the grounds that it is *"read whole, copied
whole, never edited a row at a time"*. That is exactly true of a ticket template's body,
and it gets the same treatment for the same reason.

**5. A draft has no team.** `V20` allows a ticket with no `team_id`, and `V35` already drew
the consequence for custom fields: *"a draft has no team, so a draft has no fields
available and no values"*. The same consequence lands here, in a milder form, and is stated
under *Applying*.

**6. `TriageService` already resolves a meaning to a team's word.** Its `statusFor` takes a
`StatusCategory` and asks the team's catalogue which of its own statuses means that. Name
and meaning resolution at the point of use is not a new pattern being smuggled in; it is
how Kanso already crosses the team boundary.

---

## Two levels, and why the instance one is allowed here

There are two kinds of template and they differ only in `team_id`:

- **`team_id IS NULL`** — a Kanso template. Available in every team. Editable by an
  instance admin.
- **`team_id` set** — a team's own. Available only there. Editable by anybody who may
  edit that team, which by fact 3 includes every instance admin.

That first kind is an object with no team, which is precisely what `V35` refused. The
refusal has to be answered rather than ignored, because a future reader will find the two
migrations and assume one of them is a mistake.

**The answer is that the two objects fail differently.** A custom field changes the shape
of *every ticket in a team that already exists*: define `Severity` and every board, every
detail panel, every MCP response grows a slot, retroactively, for work filed months ago.
An instance-wide field would therefore let one person alter everybody's existing data
model, which is the thing with no owner.

A template changes **nothing that exists**. It is a row in a picker. Choosing it fills a
form the person is looking at and can edit; not choosing it means it may as well not be
there. The blast radius of a bad instance template is *one bad suggestion in a list*, which
somebody deletes. The blast radius of a bad instance field is every ticket in the instance.

So the boundary `V35` was protecting is real and is not crossed here. The migration header
for `V43` will carry this paragraph, so the two rulings read as one consistent position
instead of two moods.

A second, smaller argument: Kanso ships templates out of the box, and there is no team to
ship them into. A fresh instance has no teams at all. Either the shipped templates belong
to the instance, or the first team gets them seeded and the second does not — which is
worse than either level alone.

---

## The catalogue

```sql
CREATE TABLE ticket_templates (
  id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  team_id    UUID REFERENCES teams(id) ON DELETE CASCADE,
  name       TEXT NOT NULL,
  summary    TEXT,
  body       JSONB NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE UNIQUE INDEX ticket_templates_team_name_uq
  ON ticket_templates (team_id, name) WHERE team_id IS NOT NULL;
CREATE UNIQUE INDEX ticket_templates_instance_name_uq
  ON ticket_templates (name) WHERE team_id IS NULL;

CREATE TABLE ticket_template_categories (
  template_id UUID NOT NULL REFERENCES ticket_templates(id) ON DELETE CASCADE,
  name        TEXT NOT NULL,
  PRIMARY KEY (template_id, name)
);
```

Two partial unique indexes rather than one `UNIQUE (team_id, name)`, and the difference
matters: in SQL `NULL` is not equal to `NULL`, so a plain composite unique would let an
instance admin create four templates all called `Bug` and have the database agree. The
partial index on `WHERE team_id IS NULL` is what actually says *one `Bug` at instance
level*. The other index says *one `Bug` per team*.

Across the two levels the name may repeat, and that is on purpose: a team that dislikes
Kanso's `Bug` writes its own `Bug`, and the picker shows both under their level headings.
Shadowing is not resolved automatically — see *The screens*.

`ON DELETE CASCADE` on `team_id` because a template is part of a team's configuration, like
a label: the team going away takes it. Nothing here reaches the trash, for the reason given
under *What does not move*.

### The body

```json
{
  "title": "[Bug] ",
  "description": "## What happens\n\n## What should happen\n\n## How to reproduce\n",
  "priority": "high",
  "estimate": null,
  "labels": ["bug"],
  "fields": { "Severity": "major" }
}
```

Every key is optional and an absent key means *do not pre-fill this*. That is not the same
as an empty string: `"title": ""` says the composer's title starts blank, and an absent
`title` says the composer's own seeding decides. The distinction exists so a template can
carry a description and leave everything else to the ordinary creation path.

`labels` and `fields` name **words, not identifiers.** No foreign key, by necessity for an
instance template and by choice for a team one — a template that stored a `label_id` would
break the moment the label was deleted, and would have to be either cascaded (silently
losing part of the template) or blocked (a label that cannot be deleted because a template
mentions it). Names decouple the two, and *Resolution* is where a name becomes a row.

`priority` and `estimate` are validated against the existing closed vocabularies —
`TicketPriority` and `EffortPoints.SCALE` — at write time, in Kotlin, and a bad value is
refused with the vocabulary in the message. This is the `Preferences.shortcuts` treatment:
a `jsonb` whose *shape* is enforced by the writer because the CHECK cannot reach inside it.
Unlike `shortcuts`, the meaning is enforced too, because unlike a front-end action id, a
priority is something this side knows the whole of.

There is no `status` key, and no `project`, and no `assignees`. Status because a template
spans teams whose vocabularies differ and *"which column does a new ticket start in"* is
already answered by the team's first status; project and assignee because both are
decisions about this particular piece of work, and a template that pre-assigns somebody
is a template that quietly files work onto a person who never saw it.

### Categories

A template carries any number of category names, in `ticket_template_categories`. They are
free text, they are not a vocabulary anybody manages, and a category exists exactly as long
as some template names it.

Multiple rather than one, which is the choice worth defending. A single `category TEXT`
would group the picker into a clean tree and would be less to build. It also forces a false
question the first time somebody writes a template that is both *Engineering* and *Urgent*:
one of the two has to be discarded or smuggled into the name. Labels on tickets made the
same choice for the same reason, and the picker pays for it by **filtering rather than
grouping** — a template with three categories would otherwise appear three times in one
list, which is worse than no grouping at all.

---

## Resolution happens on the server

```
GET    /api/tickets/templates?teamId=<uuid>
POST   /api/tickets/templates
GET    /api/tickets/templates/{id}
PUT    /api/tickets/templates/{id}
DELETE /api/tickets/templates/{id}
GET    /api/tickets/templates/{id}/resolved?teamId=<uuid>
```

The listing returns instance templates plus that team's own, and without `teamId` returns
the instance ones alone — which is what the settings screen asks for when an admin is
editing the shipped catalogue rather than creating a ticket.

**`/resolved` is the one that matters.** It returns the body already interpreted against a
named team:

```json
{
  "title": "[Bug] ",
  "description": "## What happens\n…",
  "priority": "high",
  "estimate": null,
  "labelIds": ["8f2c…"],
  "fieldValues": { "b41a…": "major" },
  "unresolved": { "labels": ["regression"], "fields": ["Severity"] }
}
```

A label name is matched case-insensitively against that team's labels; a field name against
that team's custom field definitions, and its value against that definition's type — a
`major` offered to a `number` field does not resolve, and says so. Anything that does not
match lands in `unresolved`.

Three reasons this is a server endpoint rather than a matching loop in the composer.

**It is one rule, in one place.** Chantier A extends the MCP to the whole product, and an
agent creating a ticket from a template needs the same resolution. Written in TypeScript in
the composer, it would have to be written a second time in Kotlin for the agent, and the
two would answer differently within a release — probably about case, probably about what
happens to a field whose type changed.

**`unresolved` is a product decision, not a leftover.** The composer prints *"this template
also sets the label `regression`, which this team does not have"*. That sentence is the
difference between a template that degrades honestly and one that silently does less than
it says. Kanso drops an inherited project silently when a ticket changes team, and that is
defensible because nobody asked for the project; here somebody did ask, by choosing the
template, so the gap is theirs to see.

**It keeps the composer stupid.** The front end receives ids and values and puts them in
form fields. It does not need the team's label list loaded, nor the field definitions, nor
any knowledge of how a `select` field stores its value.

### Access

Reads are open to any member who can see the team, like labels and statuses: a template is
a word a screen prints, and a member who could not read it would see an empty picker.

Writes split on the level. `team_id` set goes through `TicketAccess.requireTeam`.
`team_id` null requires `InstanceRole.canConfigureInstance`. Both refuse a viewer before
either check, through `requireSeatThatWrites`, and therefore refuse a viewer's agent too
without a line of MCP-aware code — which is the property `TicketAccess` was built to have.

---

## The form does not yet have the fields to fill

Stated before the rest of this section, because everything below assumes it and it was not
true when the first draft of this spec was written.

**The composer has no description field.** Its state is `title`, `teamId`, `projectId`,
`priority`, `assigneeId`, `estimate` and nothing else, and `api.createTicket`'s body type
does not carry a `description` key — though `TicketService.create` has accepted one since
`V1`. There is no label control either, and no custom field control; both are done
afterwards, on the ticket's own page.

This matters because the description skeleton is the *point*. A template offering
`## What happens` / `## What should happen` and having nowhere to put it is a template that
pre-fills a priority, which nobody needed a catalogue for.

So the composer grows, and it grows in the one shape that does not spend what it already
has. Its own header defends that: *"One title field, Enter creates — the speed that made
this worth building."* A permanently taller composer would charge every quick capture for a
feature used by some of them.

**Folded is exactly today's composer.** One title field, the five chips, `Enter` creates.
The only addition is a template picker in the footer, beside the button.

**Choosing a template unfolds it.** A description textarea appears, along with a label row
and controls for whatever custom fields the template names. `Escape` on the picker — or
clearing the template — folds it back and restores the ordinary seeded state.

The unfolded controls are the ones the ticket page already draws, reused rather than
rewritten: `ticket-labels.tsx` and `ticket-fields.tsx` exist, and a second implementation
of a `select` field's control is exactly the kind of duplication this codebase has spent
two increments removing. They currently patch a ticket that exists; the composer needs them
to edit local state instead, which is a prop, not a fork.

`description` also joins `api.createTicket`'s body type, where it should always have been.
A folded composer sends it absent, exactly as today.

## Applying a template is pre-filling a form

Choosing a template calls `/resolved` for the team
currently selected, fills the form, and **stops**. Nothing is written. The person sees the
title, the description, the priority, the labels and the field values, changes whatever
they like, and presses the same button they pressed before.

Creation then runs the paths that already exist: `POST /api/tickets`, then
`PUT /api/tickets/{id}/labels` and `PUT /api/tickets/{id}/fields` when there is anything to
put there. **No write endpoint is added to the creation path**, no service learns about
templates, and `TicketService.create` is not touched by this spec at all.

Three consequences worth stating rather than discovering.

**Changing the team re-resolves.** The team selector sits above the picker and can move
after a template is chosen. When it does, `/resolved` is called again for the new team: the
description and priority survive untouched, the labels and field values are recomputed, and
`unresolved` may grow or shrink. Anything the person has edited by hand is kept — re-resolving
replaces only what the template itself put there, which means the composer has to remember
which values came from the template. That bookkeeping is the one genuinely fiddly part of
this feature and it belongs in the composer, tested there.

**A draft gets the team-agnostic half.** A ticket created with no team can still start from
a template: the title, description, priority and estimate apply, and `labels` and `fields`
resolve against nothing and land wholesale in `unresolved`. This is `V35`'s ruling carried
forward — a draft is not yet part of any team's agreement about how work is described — and
the picker says so rather than appearing broken.

**Re-picking replaces.** Choosing a second template overwrites what the first one placed,
leaving hand-edits alone by the same bookkeeping. `Escape` on the picker clears the
template's contribution and returns the form to its ordinary seeded state.

---

## The screens

**The composer.** A picker in the footer beside the create button, showing *Kanso*
templates and *this team's* in two labelled groups, with a category filter beside it. A
template's `summary` is the line under its name. Choosing one unfolds the form as described
above. When a template resolves incompletely, an inline note under the form names what did
not resolve — never a modal, and never a refusal.

Shadowing is shown, not resolved: a team's `Bug` and Kanso's `Bug` both appear, under their
own headings. Hiding one would mean deciding which, and a team that wrote its own `Bug`
does not need Kanso to also delete the other one on their behalf.

**Settings → Templates.** A list grouped by level with the categories as filters, and an
editor: name, summary, categories, and the body as a small form — title, description,
priority, estimate, labels and fields as free-text names with a hint showing whether the
name currently matches something in the team being edited. A member of a team sees and
edits that team's templates only; an instance admin sees both levels and which is which.

There is **no category management screen**. A category is created by typing it on a
template and disappears with the last template that names it. A screen for administering a
list that has no independent existence would be a screen administering nothing.

---

## What does not move

- **No Notion mirror.** A template is not work, has no `notion_page_id`, and enqueues
  nothing on the outbox. The mirror's databases are Tickets, Projects, Teams and Docs;
  a configuration table has never been in it and this one does not start.
- **No webhook event.** `WebhookEvent` is built from `KansoEvent`, which describes work
  changing. An integration that wants to know a template was renamed does not exist.
- **No activity row.** `ActivityEntity` has five values and all five name work or a
  person. A template is neither, and `ActivityKind`'s rule — a row per scalar somebody
  will come back looking for — is not met by a template's `summary` changing.
- **No trash.** Deleting a template is deleting a template, like a label. The trash holds
  the four things `V11` enumerates and a fifth kind is a migration and a `TrashSource`
  bean, which is a large amount of machinery for an object that can be retyped in a
  minute.
- **Nothing in `docker/Caddyfile`.** Every route here is under `/api`, which the routing
  table already covers wholesale. `CaddyRoutingTableTest` stays green without an edit.
- **`TicketService` is untouched.** Worth repeating because it is the property that keeps
  this feature cheap: templates are a read-side concern that ends at the composer.

---

## Migration

`V43__ticket_templates.sql` — the highest on `main` at the time of writing is `V42`, and
the number is re-checked immediately before the commit, because another branch merging its
own migration while this one is open is exactly the thing `V36`'s header carries a scar
about.

**There is no `V32`.** The sequence jumps `V31 → V33`. That is not this spec's problem to
fix and it must not be fixed by taking the number: an instance already migrated past 32
would refuse a later-arriving `V32` under Flyway's default. It is noted here so that the
next person to find the gap does not spend the afternoon on it, and it deserves a ticket of
its own.

The migration seeds four instance templates — **Bug**, **Feature**, **Chore**, **Customer
request** — each with a description skeleton, a sensible priority, and the label names a
team is likely to have. They are seeds, not fixtures: nothing reads them by slug, no test
asserts their content, and an instance that deletes all four is in a valid state. This is
the one place this design departs from `doc_templates`, whose rows `DocTemplateRepository`
looks up by slug and which therefore cannot be deleted.

---

## Testing

**Kotlin.** The two unique indexes, including the one a plain `UNIQUE (team_id, name)`
would not catch — four instance templates named `Bug` must be refused. Body validation:
an unknown priority, an estimate off the Fibonacci scale, a malformed `fields` map. Access:
a team member refused on an instance template, an instance admin accepted on both levels, a
viewer refused on both, a member of another team refused on a team template. Resolution: a
label that matches, one that matches in a different case, one that does not exist, a field
whose value does not fit its type, and a `teamId` of `null` putting everything in
`unresolved`.

**Vitest.** The composer's bookkeeping, which is where the real complexity is: a
hand-edited field survives a team change, a template-placed field is recomputed, re-picking
replaces the first template's contribution, `Escape` restores the ordinary seed. Plus the
fold itself — that a composer with no template chosen sends exactly the body it sends
today, `description` absent rather than empty, so the quick path is provably unchanged.

**Playwright**, `31-ticket-templates.spec.ts`: pick a template, assert the form is filled,
edit one field, create, and assert the ticket carries the template's label. Then a team
template naming a label the team does not have, and assert the warning is on screen and the
ticket is still creatable.

---

## Deferred, deliberately

- **Requiring a template.** A team that wants every ticket to start from one gets
  `teams.require_template BOOLEAN` and a composer that offers no blank form. Nothing in
  this schema prevents it and nothing here implements it. It is a gate, and a gate is a
  product decision about how a team is allowed to work — it deserves the argument and does
  not get it here.
- **Child tickets.** A template that creates a checklist of sub-tickets turns one creation
  into `1 + N` rows, `N` extra numbers off the team counter under the same row lock, and
  `N` outbox jobs. That is a different transaction with different failure modes, and it is
  a chantier rather than a key in `body`.
- **An MCP tool.** `kanso_create_ticket` learning a `template` argument belongs to
  chantier A, which redesigns the whole MCP surface. Building it here would mean deciding
  the MCP's shape twice.
- **Per-project templates.** Refused on `V35`'s reasoning, which applies unchanged: a
  ticket's project is a column somebody edits, so project-scoped configuration strands
  itself the moment work is moved.
