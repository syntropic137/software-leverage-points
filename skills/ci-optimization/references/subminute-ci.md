---
title: "Subminute CI"
author: "Moab engineering (author not named on the page)"
publisher: "Moab"
source_url: "https://engineering.moab.com/posts/subminute-ci/"
published: "2026-11-27"
accessed: "2026-12-03"
content_type: "attributed-summary"
---

# Moab subminute CI case study

Read when a large Python (or similar interpreted) monorepo needs CI under a few
minutes without running fewer tests, or when weighing test selection against
running everything.

Attribution: Moab engineering. [Read the original article](https://engineering.moab.com/posts/subminute-ci/).
This is a selective paraphrased summary, not an archived copy of the article.

## Context

Moab (an ERP used as customers' financial source of truth; AWS, Terraform,
Python, Flask, SQLAlchemy, Postgres, React, TypeScript) moved a
multi-million-line codebase into a monorepo. Its first run on GitHub Actions
with pytest and xdist timed out after 3 hours. The reported result is a 58.6 s
median CI time, with weekly medians under one minute from 2026-08-29 to
2026-11-26, while test count grew to about 280% of its starting level and
runtime stayed between about 90% and 130% of its own. The article gives no full
measurement method, so treat the numbers as the team's own report.

The team frames CI time as a culture metric: one engineer adding slow tests
moves it, and fast CI matters more when engineers and agents run many threads
of work at once. It used LLMs to search for optimization opportunities.

## Findings, by lever

**Correctness boundary.** Every unit test runs on every PR. The team judged
predicting affected tests not worth the risk to customers' financial data.
Unit-test execution is unchanged; the speedups below come from doing it faster.
Some non-unit checks are conditional (migration steps, diff-only Semgrep, listed
under Elimination); those rely on the path-filter and gate rules in principle 3.

**Parallelism**

- Initialize the app once, freeze it, and fork one worker per available vCPU,
  so workers do not repeat import and setup.
- Split tests across runners by execution times from previous runs; tests with
  no history are spread by hash partitioning.
- Within a runner, assign tests to processes by Longest Processing Time first.
- Run every check as its own job and remove sequencing from the critical path
  where the dependency is not real.

**Persistent state instead of per-run setup**

- A persistent volume attached to runners holds a git mirror, so each run only
  needs a shallow fetch.
- Docker images live on that disk and serve as the Docker data root; a separate
  job bakes new images. The disk is pre-read so later reads hit warm pages.
- A development database snapshot in S3 replaces schema DDL and most fixture
  loading. Migrations are applied to the snapshot only when a PR includes them.

**Hardware**

- Third-party fast runners (Blacksmith), mostly 16 vCPU Ubuntu x64, starting in
  8 to 12 s.
- Profiling showed two 16 vCPU machines start faster than one 32 vCPU machine.

**Elimination**

- Lazy imports; defer Pydantic model compilation and Flask route building to
  first use; skip garbage collection where possible, including during the
  initial import.
- Disable telemetry and pytest plugins during test runs (keep any plugin that
  collection, isolation, or coverage enforcement depends on).
- Skip unaffected actions (migration steps without schema changes, Semgrep on
  the diff only). Note this skips checks, not unit tests.
- Faster tools: uv, ruff, ty, bun, oxlint, oxfmt; native forking instead of
  xdist.
- Report results before the runner exits, keeping cleanup off the critical
  path; resolve job dependencies by polling for completed jobs rather than
  through the GitHub API.
- FactoryBoy fixtures persist with a flush instead of a commit; migrations were
  squashed.

## Use with this skill

- Principle 3: the run-everything choice is the reference point for weighing
  test selection. Diff-scoped checks (Semgrep, migrations) still need the
  path-filter rules there.
- Principle 4: fork-after-init and duration-based scheduling are the "reduce
  repeated setup before adding parallelism" pattern at its limit.
- Principle 2: the persistent disk and database snapshot are caches; key them on
  their inputs (image digests, migration set) and test invalidation.
- Principle 5: vendor runners and machine size are operational choices; measure
  boot time as well as execution, as Moab did with 2x16 against 1x32 vCPU.

Several levers depend on Moab's stack (fork safety of the app, a snapshot-able
database, a vendor with persistent volumes). Treat results as hypotheses to
test locally. [Return to CI Optimization](../SKILL.md).
