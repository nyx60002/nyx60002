# Hi, I'm nyx60002 👋

Open-source developer focused on **small, useful, dependency-free tools** that make day-to-day developer work calmer — especially around GitHub workflow, issue discovery, and spend guardrails for autonomous agents.

## What I care about

- **TDD, always** — a failing test comes before production code.
- **Tiny surface area** — prefer the standard library over a dependency tree.
- **Clear issues** — reproducible steps, acceptance criteria, and `good first issue` labels so anyone can join.
- **Working software over big promises** — ship something you can run in one command.
- **Auditability** — every decision, release, and security boundary is visible in the repo.

## Projects

| Project | What it does | Start here |
| --- | --- | --- |
| [gh-pr-audit](https://github.com/nyx60002/gh-pr-audit) *(original)* | Dependency-free CLI that finds every open GitHub PR involving you and flags the stale ones. | [#42 — safe token redaction in URLs](https://github.com/nyx60002/gh-pr-audit/issues/42) · [label](https://github.com/nyx60002/gh-pr-audit/labels/good%20first%20issue) |
| [pygrit](https://github.com/nyx60002/pygrit) *(original)* | Test-lab harness — discovers and runs tests (sync + async, classes, setUp/tearDown) with zero dependencies. | [#13 — export `discover`](https://github.com/nyx60002/pygrit/issues/13) · [#12 — README placeholder](https://github.com/nyx60002/pygrit/issues/12) |
| [oss-issue-scout](https://github.com/Yong-yuan-X/oss-issue-scout) *(upstream; [my fork](https://github.com/nyx60002/oss-issue-scout))* | Scores & surfaces the most valuable GitHub issues to work on next. | [#3 — improve the scoring mechanism](https://github.com/Yong-yuan-X/oss-issue-scout/issues/3) |
| [subcent](https://github.com/subcent-si/subcent) *(upstream; [my fork](https://github.com/nyx60002/subcent))* | Programmable spend guardrails & semantic audit logging for autonomous AI agents. | [#7 — CLI test coverage](https://github.com/subcent-si/subcent/issues/7) |
| [cubrid-lab/pycubrid](https://github.com/cubrid-lab/pycubrid) *(upstream; [my fork](https://github.com/nyx60002/pycubrid))* | Pure-Python DB-API 2.0 driver for the CUBRID database. | [good first issue](https://github.com/cubrid-lab/pycubrid/labels/good%20first%20issue) |

## Open for first-timers

Scoped issues with reproduction steps and acceptance criteria — all open at the time of writing:

- [gh-pr-audit #42 — redaction destroys token-bearing URLs](https://github.com/nyx60002/gh-pr-audit/issues/42) (security)
- [pygrit #13 — `from pygrit import *` is broken](https://github.com/nyx60002/pygrit/issues/13) (one-line fix + test)
- [pygrit #12 — unfinished README placeholder](https://github.com/nyx60002/pygrit/issues/12) (docs)
- [pygrit #9 — timeouts to prevent hanging tests](https://github.com/nyx60002/pygrit/issues/9) (harness)
- [subcent-si/subcent #7 — CLI test coverage](https://github.com/subcent-si/subcent/issues/7) (tests; several PRs open, check before starting)

## Work in review

- [#31 — scoring preset validation, `--min-score` and an open-PR signal](https://github.com/Yong-yuan-X/oss-issue-scout/pull/31) (oss-issue-scout; 110 tests green locally)
- [#23 — append-only `audit_logs` via SQLite triggers](https://github.com/subcent-si/subcent/pull/23) (subcent, fixes [#6](https://github.com/subcent-si/subcent/issues/6))
- [#20 — reject non-finite amounts and audit the attempt](https://github.com/subcent-si/subcent/pull/20) (subcent, fixes [#2](https://github.com/subcent-si/subcent/issues/2))
- [#19 — check `git -C <dir>` commands like plain git](https://github.com/JTHCode/secretguard/pull/19) (secretguard, fixes [#14](https://github.com/JTHCode/secretguard/issues/14))

## How I work

1. Read the whole context (issue thread, code, tests) before changing anything.
2. Write one failing test, watch it fail for the right reason.
3. Write the minimal code that passes, then refactor.
4. Run the full suite and verify remote state (CI, merges) before claiming done.
5. Link every issue, commit and PR I mention.

## Third-party contributions

- [cubrid-lab/pycubrid](https://github.com/cubrid-lab/pycubrid) — pure-Python CUBRID DB-API driver. [PR #1372](https://github.com/cubrid-lab/pycubrid/pull/1372) (merged).
- [JTHCode/secretguard](https://github.com/JTHCode/secretguard) — secret-blocking hooks for coding assistants. [PR #19](https://github.com/JTHCode/secretguard/pull/19) (open).
- [subcent-si/subcent](https://github.com/subcent-si/subcent) — spend guardrails for agents. [PR #23](https://github.com/subcent-si/subcent/pull/23) (open).
- [py-pdf/pypdf](https://github.com/py-pdf/pypdf) — PDF manipulation library. [PR #4577](https://github.com/py-pdf/pypdf/pull/4577) (closed, not merged).

## Contact

The best way to reach me is an issue or pull request on [gh-pr-audit](https://github.com/nyx60002/gh-pr-audit/issues). I read everything there.

---

*This profile is maintained in commit history — no badges, no filler.*
