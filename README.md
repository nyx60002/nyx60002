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
| [gh-pr-audit](https://github.com/nyx60002/gh-pr-audit) *(original)* | Dependency-free CLI that finds every open GitHub PR involving you and flags the stale ones. | [label](https://github.com/nyx60002/gh-pr-audit/labels/good%20first%20issue) · [issue #19 — CLI exit code/truncation](https://github.com/nyx60002/gh-pr-audit/issues/19) |
| [pygrit](https://github.com/nyx60002/pygrit) *(original)* | Test-lab harness — discovers and runs tests (sync + async, classes, setUp/tearDown) with zero dependencies. | [#14 — classes needing constructor args](https://github.com/nyx60002/pygrit/issues/14) · [#15 — async inside a running loop](https://github.com/nyx60002/pygrit/issues/15) · [#16 — `Summary` ignores caller counters](https://github.com/nyx60002/pygrit/issues/16) · [#18 — CLI ignores unknown args](https://github.com/nyx60002/pygrit/issues/18) · [#19 — file roots silently empty](https://github.com/nyx60002/pygrit/issues/19) |
| [oss-issue-scout](https://github.com/Yong-yuan-X/oss-issue-scout) *(upstream; [my fork](https://github.com/nyx60002/oss-issue-scout))* | Scores & surfaces the most valuable GitHub issues to work on next. | [#3 — improve the scoring mechanism](https://github.com/Yong-yuan-X/oss-issue-scout/issues/3) |
| [subcent](https://github.com/subcent-si/subcent) *(upstream; [my fork](https://github.com/nyx60002/subcent))* | Programmable spend guardrails & semantic audit logging for autonomous AI agents. | [#7 — CLI test coverage](https://github.com/subcent-si/subcent/issues/7) |
| [cubrid-lab/pycubrid](https://github.com/cubrid-lab/pycubrid) *(upstream; [my fork](https://github.com/nyx60002/pycubrid))* | Pure-Python DB-API 2.0 driver for the CUBRID database. | [good first issue](https://github.com/cubrid-lab/pycubrid/labels/good%20first%20issue) |

## Open for first-timers

Scoped issues with reproduction steps and acceptance criteria — all open at the time of writing:

- [gh-pr-audit #19 — CLI exit code/JSON `incomplete` should reflect truncation](https://github.com/nyx60002/gh-pr-audit/issues/19) (API/CLI)
- [pygrit #18 — unknown CLI args exit 0 with 0 tests](https://github.com/nyx60002/pygrit/issues/18) (CLI validation)
- [pygrit #19 — `discover()` on a file returns nothing](https://github.com/nyx60002/pygrit/issues/19) (API)
- [pygrit #14 — classes needing constructor args](https://github.com/nyx60002/pygrit/issues/14) (enhancement)
- [pygrit #15 — async cases inside a running loop](https://github.com/nyx60002/pygrit/issues/15) (bug)
- [pygrit #16 — `Summary` ignores provided counters](https://github.com/nyx60002/pygrit/issues/16) (API)
- [pygrit #12 — unfinished README placeholder](https://github.com/nyx60002/pygrit/issues/12) (docs)
- [pygrit #9 — timeouts to prevent hanging tests](https://github.com/nyx60002/pygrit/issues/9) (harness)
- [subcent-si/subcent #7 — CLI test coverage](https://github.com/subcent-si/subcent/issues/7) (tests; several PRs open, check before starting)

## Work in review

- [#31 — scoring preset validation, `--min-score` and an open-PR signal](https://github.com/Yong-yuan-X/oss-issue-scout/pull/31) (oss-issue-scout; 110 tests green locally)
- [#23 — append-only `audit_logs` via SQLite triggers](https://github.com/subcent-si/subcent/pull/23) (subcent, fixes [#6](https://github.com/subcent-si/subcent/issues/6))
- [#20 — reject non-finite amounts and audit the attempt](https://github.com/subcent-si/subcent/pull/20) (subcent, fixes [#2](https://github.com/subcent-si/subcent/issues/2))
- [#19 — check `git -C <dir>` commands like plain git](https://github.com/JTHCode/secretguard/pull/19) (secretguard, fixes [#14](https://github.com/JTHCode/secretguard/issues/14))
- [#1376 — bounded chunk seeding in the fetch profiler](https://github.com/cubrid-lab/pycubrid/pull/1376) (pycubrid, fixes [#1299](https://github.com/cubrid-lab/pycubrid/issues/1299))
- [#48 — Nushell completion script](https://github.com/DomaAI/Codo/pull/48) (Codo, fixes [#39](https://github.com/DomaAI/Codo/issues/39))
- [#20 — manifest/hook consistency tests](https://github.com/JTHCode/secretguard/pull/20) (secretguard, fixes [#4](https://github.com/JTHCode/secretguard/issues/4))
- [#98 — happy numbers example on both engines](https://github.com/connabyss/trawl/pull/98) (trawl, fixes [#82](https://github.com/connabyss/trawl/issues/82))
- [#49 — native pt-BR README review](https://github.com/DomaAI/Codo/pull/49) (Codo, fixes [#37](https://github.com/DomaAI/Codo/issues/37))
- [#233 — pinned Ruff pre-commit hooks](https://github.com/lakshaychhaba0001-sys/openbench-ai/pull/233) (openbench-ai, refs [#84](https://github.com/lakshaychhaba0001-sys/openbench-ai/issues/84))

## How I work

1. Read the whole context (issue thread, code, tests) before changing anything.
2. Write one failing test, watch it fail for the right reason.
3. Write the minimal code that passes, then refactor.
4. Run the full suite and verify remote state (CI, merges) before claiming done.
5. Link every issue, commit and PR I mention.

## Third-party contributions

- [cubrid-lab/pycubrid](https://github.com/cubrid-lab/pycubrid) — pure-Python CUBRID DB-API driver. [PR #1372](https://github.com/cubrid-lab/pycubrid/pull/1372) (merged), [PR #1376](https://github.com/cubrid-lab/pycubrid/pull/1376) (open).
- [DomaAI/Codo](https://github.com/DomaAI/Codo) — single-file Python CLI for AI agents. [PR #48](https://github.com/DomaAI/Codo/pull/48) and [PR #49](https://github.com/DomaAI/Codo/pull/49) (open).
- [lakshaychhaba0001-sys/openbench-ai](https://github.com/lakshaychhaba0001-sys/openbench-ai) — LLM benchmarking platform. [PR #233](https://github.com/lakshaychhaba0001-sys/openbench-ai/pull/233) (open).
- [JTHCode/secretguard](https://github.com/JTHCode/secretguard) — secret-blocking hooks for coding assistants. [PR #19](https://github.com/JTHCode/secretguard/pull/19) and [PR #20](https://github.com/JTHCode/secretguard/pull/20) (open).
- [connabyss/trawl](https://github.com/connabyss/trawl) — stack language for hunting integer patterns. [PR #98](https://github.com/connabyss/trawl/pull/98) (open).
- [subcent-si/subcent](https://github.com/subcent-si/subcent) — spend guardrails for agents. [PR #23](https://github.com/subcent-si/subcent/pull/23) (open).
- [py-pdf/pypdf](https://github.com/py-pdf/pypdf) — PDF manipulation library. [PR #4577](https://github.com/py-pdf/pypdf/pull/4577) (closed, not merged).

## Contact

The best way to reach me is an issue or pull request on [gh-pr-audit](https://github.com/nyx60002/gh-pr-audit/issues). I read everything there.

---

*This profile is maintained in commit history — no badges, no filler.*
