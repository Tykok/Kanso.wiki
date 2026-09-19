# Kanso — one screen to start, and two to import

Design agreed 2026-09-19.

## Problem

Setting up a real instance at `kanso.tykok.fr` took four screens, and each one had a
way to fail that looked like a working control.

Connecting Notion through its consent screen grants a token and grants no parent
page — a state every instance passes through. The wizard offered "Create the
databases now" on that state, so the button's only possible outcome was the API's
`No Notion parent page configured`, three screens away from the field that answers
it. The import dialog's second step drew its destination `<select>` on an instance
with no team: a dropdown holding its own placeholder and nothing else, beside a Next
that could never enable — which reads as a broken control rather than as a missing
row. And the Google credentials saved in the wizard's third step were rebuilt into
the sign-in screen only by the save itself, never at boot, so the next restart came
up saying no sign-in provider was configured over a client secret that had been in
`instance_settings` all along.

Those are fixed. What they have in common is the reason for this spec: **every one of
them was a step that existed to be confirmed rather than decided.** Four screens, and
the only irreversible thing on any of them was the first.

## The wizard is one screen

The plan reduces to `needsOwner ? ["account"] : []`. No step rail, no Notion step, no
Google step, no preferences step, no "Ready" summary. Create the owner account, land
in Kanso.

`/setup` stays as a route because the sign-in screen sends an unclaimed instance to
it, and it answers the only question it has left: with an owner already there, it
redirects to the board rather than drawing an empty wizard.

Nothing is lost by deleting the preferences step: `settings/appearance-section.tsx`
already offers theme, accent, density and the sidebar mode, in the same words. It was
the same screen twice, and the wizard's copy was the one nobody came back to.

**`onboarded_at` moves to the server.** It is stamped by the account creation itself —
`POST /api/setup/owner` and the invitation acceptance — instead of by the preferences
step. This is the one hidden dependency of the deletion: the routing guard sends
anybody without the stamp back into the wizard, so a wizard with nothing left to ask
would bounce every new account forever.

**What replaces the nudge:** the sidebar's onboarding checklist, which already tracks
`notionConfigured` alongside the first team and the first ticket. A wizard step is a
question asked once, at the moment somebody has the least context; a checklist is the
same question, asked where the answer starts to matter.

## Connections, two gestures

Settings becomes the only place Notion is wired up, and wiring it up is:

```
[Connect Notion]  →  consent  →  Parent page [ ▾ ]  →  [Save]
                                 ↳ connected to “Acme” · 4 databases created · 0 queued
```

**Saving the page creates the databases.** Choosing where Kanso may create its four
databases *is* the instruction to create them; a second button asking the same thing
is the step this instance got stuck on. The bootstrap route stays, unchanged and
reachable, for the force-recreate case.

The chaining is done in the client — save, then bootstrap when the databases do not
exist yet — rather than folded into `POST /api/setup/notion`. Two requests, and each
one's failure lands on the card that caused it. Folded into the save, that endpoint
would become eight Notion round trips deep, and every MCP caller would inherit a
latency it never asked for.

**The pasted token folds away**, behind the link that already hides it in the wizard,
and `Test connection` folds with it. It was written to catch a typo in a token, and
with consent as the way in there is no token to mistype; beside the field it is still
the right button, on the screen it is one more control to read past.

## The import is two screens

Five steps become two, because three of them were confirmations of the server's own
guesses.

**A — the plan.** What each Notion database becomes, the destination team, and the
relation warnings. Discovering the bases stops being a step: it is this screen's
loading state, and its "Kanso cannot read this workspace" sentence becomes this
screen's header. Columns and people move into one `<details>`, closed, pre-filled from
the schema suggestion and the person correspondence exactly as they are today, and
mounted only when it is opened — a panel nobody unfolds must not spend a request on
`peopleSeen`.

**B — the preview, and the one button that writes.** Unchanged. The dialog's promise
is unchanged with it: nothing is written before this screen.

**The fold has a cost and a counterweight.** A suggestion that is wrong about a base
is now behind a pleat, and would be discovered at the preview or not at all. So the
summary carries the numbers: *Columns and people — 7 fields guessed, 3 people matched,
1 unmatched*. A bad match is visible without unfolding; unfolding is for correcting
it.

**`hasPeople` dies with step 4.** It exists today so that the way forwards and the way
back cannot disagree about whether a step exists. With no step to skip there is
nothing to agree about — the people block is in the panel or it is not.

## Deleted, renamed

```
deleted   setup/notion-step.tsx, google-step.tsx, preferences-step.tsx,
          done-step.tsx, notion-import-card.tsx, frame.tsx's StepRail/STEP_NAMES,
          inbox/import-step-one.tsx
renamed   inbox/import-step-two.tsx   → import-plan.tsx
          inbox/import-step-three.tsx → import-confirm.tsx
kept      inbox/import-step-columns.tsx, import-step-people.tsx — mounted inside
          the plan's panel rather than as steps of their own
```

`ImportFirstTeam` stays where the September fix put it, and is now the only place a
first team is named: the wizard card that used to offer it is one of the deletions.

## Accepted consequences

- **A fresh instance reaches the board with Notion unconfigured**, every time. That is
  the trade for one screen: the mirror is opt-in, found through the checklist rather
  than through a step nobody could skip without reading.
- **`e2e/30-setup-import.spec.ts`, `e2e/import.spec.ts` and `e2e/support.ts` are
  rewritten, not adjusted.** They drive the wizard step by step and assert the import's
  five headings; both change shape.
- **An operator who liked the wizard's Google step now sets Google up in settings.**
  The screen is the same one that was already there.

## What this supersedes

`Spec - First-run setup, local accounts, preferences` (2026-08-06) decided the four
steps and the table of who sees which. Its precedence rule — an environment variable
always wins over the database — is untouched and still governs every setting here.
`Spec - Importing somebody else's workspace` decided what an import means; only the
number of screens it is asked through changes.
