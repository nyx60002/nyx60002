# Hi, I'm nyx60002 👋

Open-source developer focused on **small, useful, dependency-free tools** that make day-to-day developer work calmer — especially around GitHub workflow, issue discovery, and spend guardrails for autonomous agents.

## What I care about

- **TDD, always** — a failing test comes before production code.
- **Tiny surface area** — prefer the standard library over a dependency tree.
- **Clear issues** — reproducible steps, acceptance criteria, and `good first issue` labels so anyone can join.
- **Working software over big promises** — ship something you can run in one command.
- **Auditability** — every decision, release, and security boundary is visible in the repo.

## Projects

| Project | What it does | Good first issue |
| --- | --- | --- |
| [gh-pr-audit](https://github.com/nyx60002/gh-pr-audit) | Dependency-free CLI that finds every open GitHub PR involving you and flags the stale ones. | [good first issue](https://github.com/nyx60002/gh-pr-audit/labels/good%20first%20issue) |
| [subcent](https://github.com/nyx60002/subcent) | Programmable spend guardrails & semantic audit logging for autonomous AI agents. Zero-dependency, fail-closed spend caps. | [good first issue](https://github.com/nyx60002/subcent/labels/good%20first%20issue) |
| [oss-issue-scout](https://github.com/nyx60002/oss-issue-scout) | Scores & surfaces the most valuable GitHub issues to work on next, with filters for language, difficulty and impact. | [good first issue](https://github.com/nyx60002/oss-issue-scout/labels/good%20first%20issue) |
| [pygrit](https://github.com/nyx60002/pygrit) | Test-lab harness — discovers and runs tests (sync + async, classes, setUp/tearDown) with zero dependencies. | [good first issue](https://github.com/nyx60002/pygrit/labels/good%20first%20issue) |
| [defi-fund](https://github.com/nyx60002/defi-fund) | Portfolio management with BTC as unit of account; fund-distribution helpers for community / commons budgets. | [good first issue](https://github.com/nyx60002/defi-fund/labels/good%20first%20issue) |
| [pycubrid](https://github.com/nyx60002/pycubrid) | Pure-Python DB-API 2.0 driver for the CUBRID database. No C extensions, implements PEP 249. | [good first issue](https://github.com/nyx60002/pycubrid/labels/good%20first%20issue) |

## Open for first-timers

Ready-made, scoped `good first issue` labels are on every project above. A few current ones:

- [pygrit #9 — Timeouts para testes](https://github.com/nyx60002/pygrit/issues/9) (hang prevention)
- [oss-issue-scout #9 — Tabela desalinhada com caracteres largos](https://github.com/nyx60002/oss-issue-scout/issues/9) (CJK/emoji alignment)
- [oss-issue-scout #11 — `--min-score` no backfill](https://github.com/nyx60002/oss-issue-scout/issues/11) (bug, TDD)
- [gh-pr-audit #38 — `--only-stale`](https://github.com/nyx60002/gh-pr-audit/issues/38) (feature, automação)
- [subcent #6 — Testes de concorrência do guard de gasto](https://github.com/nyx60002/subcent/issues/6) (threads/processes)

Security: [subcent #7 — modelo de ameaças e integridade do log de auditoria](https://github.com/nyx60002/subcent/issues/7) (documentação/design); [defi-fund #17 — redação de chaves em logs](https://github.com/nyx60002/defi-fund/issues/17) (redação de segredos, TDD).

## Current project

[pygrit](https://github.com/nyx60002/pygrit) — a zero-dependency test-lab harness (discovers and runs sync + async tests, classes with `setUp`/`tearDown`, resilient to broken modules).

## How I work

1. Read the whole context (issue thread, code, tests) before changing anything.
2. Write one failing test, watch it fail for the right reason.
3. Write the minimal code that passes, then refactor.
4. Run the full suite and verify remote state (CI, merges) before claiming done.
5. Link every issue, commit and PR I mention.

## Third-party contributions

- [cubrid-lab/pycubrid](https://github.com/cubrid-lab/pycubrid) — pure-Python CUBRID DB-API driver. [PR #1372](https://github.com/cubrid-lab/pycubrid/pull/1372) (merged).
- [py-pdf/pypdf](https://github.com/py-pdf/pypdf) — PDF manipulation library. [PR #4577](https://github.com/py-pdf/pypdf/pull/4577) (open, CI green, awaiting maintainer review).

## Contact

The best way to reach me is an issue or pull request on [gh-pr-audit](https://github.com/nyx60002/gh-pr-audit/issues). I read everything there.

---

*This profile is maintained in commit history — no badges, no filler.*