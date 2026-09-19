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

- **Run it, on your own server.** [Self-hosting Kanso](https://github.com/Tykok/Kanso/blob/main/docs/self-hosting.md) — one image, one
  domain, your own Postgres. The two variables you must set, how to bring your own
  database or let Compose provide one, TLS, upgrades and backups. That page lives in the
  repository, beside the `docker/` files it describes.
- **Understand how it is built.** [Architecture and the limits of the Notion mirror](https://github.com/Tykok/Kanso/blob/main/docs/architecture.md)
  — the shape of the system, and the argument for why Notion is a mirror rather than a
  database. ([En français](https://github.com/Tykok/Kanso/blob/main/docs/architecture.fr.md).) In the repository as well,
  for the same reason.
- **Know what is knowingly unfinished.** [Follow-ups](https://github.com/Tykok/Kanso/wiki/Follow-ups) — gaps found in
  review, judged not to block a merge, and left deliberately, with the reasoning.

## The design record

Every feature in Kanso was written twice before it shipped. First a **spec**: prose
arguing what the thing should do and why, decided before any code. Then a **plan**: the
step-by-step implementation that spec was turned into — files, tests, commits. Both are
kept, and both are here.

- **19 specs** — read these to understand what Kanso does and why it does it
  that way. They read as arguments, not checklists, and several are the clearest
  explanation of a feature that exists.
- **15 plans** — the execution record. Long, and useful mainly when you are
  about to change the thing they built.

The sidebar lists both, oldest first. Specs are named `Spec - …` and plans `Plan - …`.

---

These pages were the repository's `docs/` directory until September 2026. What stayed here
is everything that cannot go stale. A spec or a plan describes a decision taken on a date;
it makes no claim about the present, so it never disagrees with the code. Three documents
went back to the repository — self-hosting and the two architecture pages — because they
describe a moving artefact instead: a sentence about `docker/`, or about the shape the
system has today, can be falsified by the next commit, and the only place that is caught is
the pull request making the change.

Documents here still cite each other by their old `docs/…` paths. For the three that went
back, those paths are accurate again. For the rest, read them as the names the files had on
the day the document was written.
