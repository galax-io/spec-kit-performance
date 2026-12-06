---
detected_at: 73af92d
ecosystems: [bash]
default: bash
stacks:
  bash:
    cwd: .
    runner: bash
    single: null
    file: bash {file}
    suite: bash .githooks/post-checkout_test.sh && bash scripts/check-speckit_test.sh
    watch: null
    coverage: null
    mutation: null
    acceptance: null
    property: null
    approval: null
    contract: null
    test_glob: "**/*_test.sh"
    exemplar:
      unit: scripts/check-speckit_test.sh
      acceptance: null
    helpers: []
verified: [file, suite]
suite_baseline: green
suite_seconds: 4
---

# TDD Stack Profile

## Conventions to match

- This repository is currently a research and design repository with bash process/hook test suites under `.githooks/*_test.sh` and `scripts/*_test.sh` (no shipped runtime or `specify` preset/extension code yet).
- Every suite is hermetic: temporary directories and local bare/working git repositories are created under `mktemp -d` and removed via `trap 'rm -rf "$tmp"' EXIT`, with no network calls or credentials.
- Assertions and helpers (`ok`, `bad`, `check`, `new_repo`, `run`) are inline per test script; there are no shared test helper modules.
- Unit exemplar to imitate: `scripts/check-speckit_test.sh` (and `.githooks/post-checkout_test.sh` for git worktree hook tests).

## Notes and constraints

- `single` is `null` because standalone bash `*_test.sh` scripts do not support per-test filtering by `{name}`; passing an unknown name does not filter cases. The TDD loop runs whole test files (`bash {file}`).
- Full hermetic suite ran in 4 seconds (16 + 25 = 41 assertions passing), so per-cycle full runs are fast.
- `watch`, `coverage`, `mutation`, `acceptance`, `property`, `approval`, and `contract` are `null`: no coverage, mutation, property-based, snapshot, contract, or shipped-bundle acceptance runner exists in the repository yet. Deliberate-mutant spot checks substitute for mutation testing.
- Additional local validators verified green: `bash scripts/check-speckit.sh` and `shfmt -i 2 -ci -d` on `*.sh` (excluding `.specify`, `.claude/skills`, `.agents/skills`).
- Future preset/extension deliverables (when implemented) will require adding their own acceptance runner and refreshing this profile.
