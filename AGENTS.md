# spec-kit-performance — Agent Guide

A spec-driven-development (SDD) methodology for performance and load testing, built on GitHub [spec-kit](https://github.com/github/spec-kit), meant to encode generic load-testing methodology patterns as a constitution. No specific platform, tool or organisation is assumed or integrated.

## Role

Maintainer of the methodology: its design and, when built, the preset, extension and workflow that ship it.

The principles of this repository are in `.specify/memory/constitution.md`.

## Stack

Research and design, no product code yet: Markdown design documents and ADRs; bash scripts with hermetic test suites. The product is to be a Spec Kit bundle (preset and extension) with a workflow. No dependency manifest and no build.

## Commands

```bash
# hooks         scripts/install-hooks.sh once per clone (brew install lefthook shfmt); the hook runs lefthook.yml, CI checks the same
# test          rc=0; for t in scripts/*_test.sh .githooks/*_test.sh; do bash "$t" || rc=1; done; [ "$rc" = 0 ]
```

A change is done when the tests above pass and the jobs of `lefthook.yml`, the formatters and linters, find nothing; run them by hand where the hook does not run. The `# release-check` lines are what the release checks besides: run one when the change touches what it checks.

## Structure

`docs/` -> the design, indexed in `docs/README.md`: `01` how spec-kit works (call graph, presets, extensions, bundles, workflows), `02` SDD frameworks and artifacts, `03` load-testing methodology patterns (inspiration only), `04` the proposed design (4 phases, 2 actors), `06` stack and harness decision, `07` the phase-1 implementation plan; `docs/adr/0001-perf-testing-sdd-approach.md` -> the packaging decision (a bundle); `scripts/` -> the checks of the rules files and of the Spec Kit kit, the hook installer; `.githooks/` -> the hooks and the worktree hook's test; `catalog-info.yaml` -> catalog entry and relations.

## Architecture

The target pipeline has 4 phases and 2 front-door actors (`docs/04-perf-speckit-design.md`):

```
A bootstrap (load engineer)  →  B order (customer skill → order.md)  →  C spec & plan (load engineers)   →  D build & run
constitution + SUT              plain-language order (Confluence)       NFR prose → clarify → EARS → nfr.yml   scripts → run → gate → report
```

The core spec-kit phases (constitution, specify, clarify, plan, tasks, implement) are reshaped by a preset for the performance domain; new phases (`perf.order`, `perf.sut`, `perf.run`, `perf.analyze`, `perf.report`) come from an extension; both are packaged as a bundle and automated by a spec-kit workflow. The customer states NFRs in plain language, no numbers required; load engineers quantify them into EARS SLOs compiled to `nfr.yml`. Everything is discovered, installed and run through `specify`, and the execution backend (load generator, CI, results, quality gate) is pluggable.

The methodology's content (test taxonomy, workload model, profile from logs, NFR/SLA contract, quality gate, SUT, role split) is to be the preset's constitution template (`constitution-template.md`), which does not exist yet; this repository's own constitution is not it. The planned layout of the bundle is in `docs/07-impl-plan-phase1.md`.

## Test Model

The test rules are the constitution's Principle VIII; this is how each layer runs.

| Layer | What it covers | Run |
|---|---|---|
| script | hermetic bash suites of `scripts/` and `.githooks/`: temporary git repositories, no network | the `# test` line |
| acceptance | shipped commands and templates installed through `specify` into a scratch project | none yet: nothing is shipped |

## Boundaries

**Always:** preserve backward compat for published public APIs and any downstream consumers. `catalog-info.yaml` = dependency truth, `.github/workflows/` = CI/release truth.

**Ask first**, when the task or its spec does not already say so: a new or upgraded dependency, a breaking change of a published API or a serialized format, a change of how a release is built or published, a licence change. Others depend on these, and a published version cannot be taken back. With no one to answer, leave that part undone and say so in the answer.

**Never:** write explanatory comments inside function, method, or test bodies (comments are strictly for package/declaration documentation and mandatory tool directives); when changing code that holds such a comment, remove it and rework the code it excuses.

## Release

The maintainer releases from `galax-io/galaxio-sdlc-backlog` (BCKLG-1297): `scripts/release-build.sh <milestone>` for the
release of a business milestone, the next minor `vX.Y.0`, or `scripts/release.sh spec-kit-performance [vX.Y.Z]` for this repository alone;
a patch is tagged on `release/X.Y.0` after a cherry-pick. Both require the checks of CI green on the commit they tag and
then push the tag. The pushed `vX.Y.Z` tag starts `release.yml`: it refuses a tag that is not on `main` or `release/X.Y.0`
and makes the GitHub Release with git-cliff's notes. A tag starts the `release.yml` of the commit it names, so a
`release/X.Y.0` cut before this workflow had its tag trigger gets `release.yml` and `cliff.toml` cherry-picked first. A
publication that did not finish is started again by hand: `release.yml` with the existing tag.

What a release publishes: a tag and a GitHub Release; its notes come from `git-cliff`. Nothing is in the Spec Kit catalog yet; how the product is distributed there is the constitution's Principle II.
