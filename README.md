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
| [gh-pr-audit](https://github.com/nyx60002/gh-pr-audit) *(original)* | Dependency-free CLI that finds every open GitHub PR involving you and flags the stale ones. | [#47 — redact Bearer/query tokens](https://github.com/nyx60002/gh-pr-audit/issues/47) · [all issues](https://github.com/nyx60002/gh-pr-audit/issues) |
| [pygrit](https://github.com/nyx60002/pygrit) *(original)* | Test-lab harness — discovers and runs tests (sync + async, classes, setUp/tearDown) with zero dependencies. | [#33 — timed-out cases keep daemon threads](https://github.com/nyx60002/pygrit/issues/33) · [all issues](https://github.com/nyx60002/pygrit/issues) |
| [oss-issue-scout](https://github.com/Yong-yuan-X/oss-issue-scout) *(upstream; [my fork](https://github.com/nyx60002/oss-issue-scout))* | Scores & surfaces the most valuable GitHub issues to work on next. | [#34 — wide-character table alignment](https://github.com/Yong-yuan-X/oss-issue-scout/issues/34) · [#3 — scoring](https://github.com/Yong-yuan-X/oss-issue-scout/issues/3) |
| [subcent](https://github.com/subcent-si/subcent) *(upstream; [my fork](https://github.com/nyx60002/subcent))* | Programmable spend guardrails & semantic audit logging for autonomous AI agents. | [#7 — CLI test coverage](https://github.com/subcent-si/subcent/issues/7) |
| [cubrid-lab/pycubrid](https://github.com/cubrid-lab/pycubrid) *(upstream; [my fork](https://github.com/nyx60002/pycubrid))* | Pure-Python DB-API 2.0 driver for the CUBRID database. | [good first issue](https://github.com/cubrid-lab/pycubrid/labels/good%20first%20issue) |

## Open for first-timers

Scoped issues with reproduction steps and acceptance criteria — all open at the time of writing:

- [gh-pr-audit #47 — redact `Bearer` and `?token=` secrets in gh errors](https://github.com/nyx60002/gh-pr-audit/issues/47) (security, stdlib regex)
- [pygrit #33 — timeout leaves daemon threads running](https://github.com/nyx60002/pygrit/issues/33) (API design)
- [oss-issue-scout #34 — table alignment with CJK/emoji](https://github.com/Yong-yuan-X/oss-issue-scout/issues/34) (upstream, stdlib `unicodedata`)
- [subcent-si/subcent #7 — CLI test coverage](https://github.com/subcent-si/subcent/issues/7) (tests; several PRs open, check before starting)

## Work in review

- [#31 — scoring preset validation, `--min-score` and an open-PR signal](https://github.com/Yong-yuan-X/oss-issue-scout/pull/31) (oss-issue-scout; 110 tests green locally)
- [#23 — append-only `audit_logs` via SQLite triggers](https://github.com/subcent-si/subcent/pull/23) (subcent, fixes [#6](https://github.com/subcent-si/subcent/issues/6))
- [#20 — reject non-finite amounts and audit the attempt](https://github.com/subcent-si/subcent/pull/20) (subcent, fixes [#2](https://github.com/subcent-si/subcent/issues/2))
- [#19 — check `git -C <dir>` commands like plain git](https://github.com/JTHCode/secretguard/pull/19) (secretguard, fixes [#14](https://github.com/JTHCode/secretguard/issues/14))
- [#1376 — bounded chunk seeding in the fetch profiler](https://github.com/cubrid-lab/pycubrid/pull/1376) (pycubrid, fixes [#1299](https://github.com/cubrid-lab/pycubrid/issues/1299))
- [#48 — Nushell completion script](https://github.com/DomaAI/Codo/pull/48) (Codo, fixes [#39](https://github.com/DomaAI/Codo/issues/39))
- [#20 — manifest/hook consistency tests](https://github.com/JTHCode/secretguard/pull/20) (secretguard, fixes [#4](https://github.com/JTHCode/secretguard/issues/4))
- [#21 — installation troubleshooting matrix](https://github.com/JTHCode/secretguard/pull/21) (secretguard, fixes [#3](https://github.com/JTHCode/secretguard/issues/3))
- [#104 — roadmap links and baseline note](https://github.com/pranjalparmar/fastdocparse/pull/104) (fastdocparse, fixes [#98](https://github.com/pranjalparmar/fastdocparse/issues/98))
- [#26 — marketplace manifest consistency test](https://github.com/JTHCode/secretguard/pull/26) (secretguard, fixes [#25](https://github.com/JTHCode/secretguard/issues/25))
- [#24 — `word_count()` on any whitespace](https://github.com/stelladream/textkit/pull/24) (textkit, fixes [#1](https://github.com/stelladream/textkit/issues/1))
- [#5 — skip checkout when already on main](https://github.com/TiagoMauricio/tmgit/pull/5) (tmgit, fixes [#4](https://github.com/TiagoMauricio/tmgit/issues/4))
- [#233 — pinned Ruff pre-commit hooks](https://github.com/lakshaychhaba0001-sys/openbench-ai/pull/233) (openbench-ai, refs [#84](https://github.com/lakshaychhaba0001-sys/openbench-ai/issues/84))

## How I work

1. Read the whole context (issue thread, code, tests) before changing anything.
2. Write one failing test, watch it fail for the right reason.
3. Write the minimal code that passes, then refactor.
4. Run the full suite and verify remote state (CI, merges) before claiming done.
5. Link every issue, commit and PR I mention.

## Third-party contributions

- [cubrid-lab/pycubrid](https://github.com/cubrid-lab/pycubrid) — pure-Python CUBRID DB-API driver. [PR #1372](https://github.com/cubrid-lab/pycubrid/pull/1372) (merged), [PR #1376](https://github.com/cubrid-lab/pycubrid/pull/1376) (open).
- [DomaAI/Codo](https://github.com/DomaAI/Codo) — single-file Python CLI for AI agents. [PR #48](https://github.com/DomaAI/Codo/pull/48) (open), [PR #49](https://github.com/DomaAI/Codo/pull/49) (merged).
- [connabyss/trawl](https://github.com/connabyss/trawl) — stack language for integer hunts. [PR #98](https://github.com/connabyss/trawl/pull/98) was closed unmerged because issue #82 had already been claimed by another contributor.
- [pranjalparmar/fastdocparse](https://github.com/pranjalparmar/fastdocparse) — schema-driven document extraction. [PR #104](https://github.com/pranjalparmar/fastdocparse/pull/104) (open).
- [lakshaychhaba0001-sys/openbench-ai](https://github.com/lakshaychhaba0001-sys/openbench-ai) — LLM benchmarking platform. [PR #233](https://github.com/lakshaychhaba0001-sys/openbench-ai/pull/233) (open).
- [JTHCode/secretguard](https://github.com/JTHCode/secretguard) — secret-blocking hooks. [PR #19](https://github.com/JTHCode/secretguard/pull/19), [#20](https://github.com/JTHCode/secretguard/pull/20), [#21](https://github.com/JTHCode/secretguard/pull/21) and [#26](https://github.com/JTHCode/secretguard/pull/26) (open).
- [stelladream/textkit](https://github.com/stelladream/textkit) — tiny Korean-language text helpers. [PR #24](https://github.com/stelladream/textkit/pull/24) (closed as a duplicate of [#23](https://github.com/stelladream/textkit/pull/23), which had green CI).
- [TiagoMauricio/tmgit](https://github.com/TiagoMauricio/tmgit) — opinionated git wrapper. [PR #5](https://github.com/TiagoMauricio/tmgit/pull/5) (open).
- [subcent-si/subcent](https://github.com/subcent-si/subcent) — spend guardrails for agents. [PR #23](https://github.com/subcent-si/subcent/pull/23) (open).
- [py-pdf/pypdf](https://github.com/py-pdf/pypdf) — PDF manipulation library. [PR #4577](https://github.com/py-pdf/pypdf/pull/4577) (closed, not merged).

## Contact

The best way to reach me is an issue or pull request on [gh-pr-audit](https://github.com/nyx60002/gh-pr-audit/issues). I read everything there.

---

*This profile is maintained in commit history — no badges, no filler.*
