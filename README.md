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
| [gh-pr-audit](https://github.com/nyx60002/gh-pr-audit) *(original)* | Dependency-free CLI that finds every open GitHub PR involving you and flags the stale ones. | [good first issue](https://github.com/nyx60002/gh-pr-audit/labels/good%20first%20issue) |
| [pygrit](https://github.com/nyx60002/pygrit) *(original)* | Test-lab harness — discovers and runs tests (sync + async, classes, setUp/tearDown) with zero dependencies. | [good first issue](https://github.com/nyx60002/pygrit/labels/good%20first%20issue) |
| [oss-issue-scout](https://github.com/Yong-yuan-X/oss-issue-scout) *(upstream; [my fork](https://github.com/nyx60002/oss-issue-scout))* | Scores & surfaces the most valuable GitHub issues to work on next. | [open issues](https://github.com/Yong-yuan-X/oss-issue-scout/issues) |
| [subcent](https://github.com/subcent-si/subcent) *(upstream; [my fork](https://github.com/nyx60002/subcent))* | Programmable spend guardrails & semantic audit logging for autonomous AI agents. | [#7 — test coverage for the CLI](https://github.com/subcent-si/subcent/issues/7) |
| [cubrid-lab/pycubrid](https://github.com/cubrid-lab/pycubrid) *(upstream; [my fork](https://github.com/nyx60002/pycubrid))* | Pure-Python DB-API 2.0 driver for the CUBRID database. | [good first issue](https://github.com/cubrid-lab/pycubrid/labels/good%20first%20issue) |

## Open for first-timers

Ready-made, scoped `good first issue` labels are on every project above. A few current ones:

- [pygrit #9 — Timeouts para testes](https://github.com/nyx60002/pygrit/issues/9) (hang prevention)
- [pygrit #10 — `discover()` reportar módulos ignorados](https://github.com/nyx60002/pygrit/issues/10) (feature, TDD)
- [gh-pr-audit #38 — `--only-stale`](https://github.com/nyx60002/gh-pr-audit/issues/38) (feature, automação)
- [gh-pr-audit #39 — `fetch_checks` trata timeouts](https://github.com/nyx60002/gh-pr-audit/issues/39) (bug, TDD)
- [cubrid-lab/pycubrid #1290 — clarear efeitos persistentes no recipe SQLAlchemy](https://github.com/cubrid-lab/pycubrid/issues/1290) (docs)
- [subcent-si/subcent #7 — cobertura de testes do CLI](https://github.com/subcent-si/subcent/issues/7) (testes)

Security: aberto em [cubrid-lab/pycubrid](https://github.com/cubrid-lab/pycubrid/issues) e [gh-pr-audit](https://github.com/nyx60002/gh-pr-audit/issues).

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
- [py-pdf/pypdf](https://github.com/py-pdf/pypdf) — PDF manipulation library. [PR #4524](https://github.com/py-pdf/pypdf/pull/4524) (open, 19 checks green, awaiting maintainer review).

## Contact

The best way to reach me is an issue or pull request on [gh-pr-audit](https://github.com/nyx60002/gh-pr-audit/issues). I read everything there.

---

*This profile is maintained in commit history — no badges, no filler.*