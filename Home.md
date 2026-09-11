# Kanso

Kanso runs a project end to end — teams, projects, tickets, cycles, a roadmap, a timeline
that knows its dependencies and warns about overlap, workload per person — and keeps the
documents that explain the work next to the work itself. **Postgres is the operational
source of truth and Notion is an asynchronous mirror**: the people who move work forward
every day live in Kanso, everyone else keeps reading the same data in Notion, and Kanso
stays fully usable when Notion is down.

The code is at [Tykok/Kanso](https://github.com/Tykok/Kanso). This wiki is its
documentation.

## Which page do you want

- **Run it, on your own server.** [Self-hosting Kanso](https://github.com/Tykok/Kanso/wiki/Self-hosting-Kanso) — one image, one
  domain, your own Postgres. The two variables you must set, how to bring your own
  database or let Compose provide one, TLS, upgrades and backups.
- **Understand how it is built.** [Architecture and the limits of the Notion mirror](https://github.com/Tykok/Kanso/wiki/Architecture-and-the-limits-of-the-Notion-mirror)
  — the shape of the system, and the argument for why Notion is a mirror rather than a
  database. ([En français](https://github.com/Tykok/Kanso/wiki/Architecture-et-limites-du-miroir-Notion).)
- **Know what is knowingly unfinished.** [Follow-ups](https://github.com/Tykok/Kanso/wiki/Follow-ups) — gaps found in
  review, judged not to block a merge, and left deliberately, with the reasoning.

## The design record

Every feature in Kanso was written twice before it shipped. First a **spec**: prose
arguing what the thing should do and why, decided before any code. Then a **plan**: the
step-by-step implementation that spec was turned into — files, tests, commits. Both are
kept, and both are here.

- **17 specs** — read these to understand what Kanso does and why it does it
  that way. They read as arguments, not checklists, and several are the clearest
  explanation of a feature that exists.
- **14 plans** — the execution record. Long, and useful mainly when you are
  about to change the thing they built.

The sidebar lists both, oldest first. Specs are named `Spec - …` and plans `Plan - …`.

---

These pages were the repository's `docs/` directory until September 2026. The wiki is now
the only copy: some of the older documents still refer to sibling files by their old
`docs/…` path, which no longer exists.
