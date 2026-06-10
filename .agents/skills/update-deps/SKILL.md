---
name: update-deps
description: >-
  Update all project dependencies to their latest releases and verify lint and
  tests pass. Use when the user asks to update packages, bump dependencies,
  upgrade npm/pnpm/yarn/cargo/pip packages, refresh lockfiles, or keep deps
  current.
---

# Update Dependencies

Please update all my packages to the latest release and ensure all tests/lint pass.

If any changes are required, please let me know before making further changes

## Scope

- **In scope**: dependency version bumps, lockfile regeneration, install commands
- **Out of scope without approval**: application code changes, config edits, CI/workflow changes, test rewrites, or suppressing failures

## Workflow

Copy this checklist and track progress:

```
Task Progress:
- [ ] Step 1: Detect ecosystem and tooling
- [ ] Step 2: Baseline — run lint and tests (record current state)
- [ ] Step 3: Update dependencies to latest releases
- [ ] Step 4: Install and regenerate lockfiles
- [ ] Step 5: Run lint and tests
- [ ] Step 6: Report results or stop for approval
```

### Step 1: Detect ecosystem

Inspect the project root for dependency manifests and lockfiles:

| Ecosystem | Manifests | Lockfiles | Update command |
|-----------|-----------|-----------|----------------|
| npm | `package.json` | `package-lock.json` | `npx npm-check-updates -u` then `npm install` |
| pnpm | `package.json` | `pnpm-lock.yaml` | `pnpm up --latest` |
| yarn | `package.json` | `yarn.lock` | `yarn up` (Berry) or `npx npm-check-updates -u` + `yarn install` (Classic) |
| bun | `package.json` | `bun.lock` / `bun.lockb` | `bun update --latest` |
| cargo | `Cargo.toml` | `Cargo.lock` | `cargo update` (respects semver in Cargo.toml; use `cargo upgrade` if `cargo-edit` is installed and user wants major bumps) |
| pip | `requirements.txt`, `pyproject.toml` | — | Update pins in manifest, then reinstall |
| poetry | `pyproject.toml` | `poetry.lock` | `poetry update` |
| go | `go.mod` | `go.sum` | `go get -u ./...` then `go mod tidy` |

Prefer the project's existing package manager — do not switch tooling.

Also detect quality gates from project scripts/config:

- **Lint**: `lint`, `check`, `biome`, `eslint`, `ruff`, `clippy`, etc.
- **Test**: `test`, `vitest`, `jest`, `pytest`, `cargo test`, etc.
- **Typecheck**: `typecheck`, `tsc`, `mypy`, etc. — run if present and commonly required before merge

Read `package.json` scripts, `Makefile`, `justfile`, `Taskfile`, or CI config to find the canonical commands. Use project-documented commands (e.g. `npm run check`) over guessing.

### Step 2: Baseline

Run lint and test commands **before** updating. Note whether they already pass or fail.

If baseline already fails, stop and tell the user — do not proceed with updates until they confirm.

### Step 3: Update to latest releases

Update **all** direct dependencies (and devDependencies) to their latest stable releases.

- Prefer non-interactive, reproducible commands
- For npm: use `npx npm-check-updates -u` to rewrite `package.json`, then install
- Record what changed: package name, old version → new version
- Do not pin to older versions unless the user explicitly requests it

### Step 4: Install

Run the appropriate install command so lockfiles are regenerated and consistent:

```bash
npm install          # npm
pnpm install         # pnpm
yarn install         # yarn
bun install          # bun
cargo build          # cargo (updates lock via build)
poetry install       # poetry
```

Commit lockfile changes together with manifest changes when the user asks for a commit.

### Step 5: Verify

Run lint and test commands from Step 1. Run typecheck too if the project has it.

Fix loop rules:

- **Lockfile or install errors** → fix within scope (re-run install, resolve peer dep conflicts via version bumps only)
- **Lint/test/type failures caused by dependency upgrades** → **STOP**. Do not edit application code, tests, or config yet.

### Step 6: Report or stop for approval

**If everything passes**, summarize:

```markdown
## Dependency update complete

### Updated (N packages)
| Package | Before | After |
|---------|--------|-------|
| ... | x.y.z | a.b.c |

### Verification
- Lint: passed (`<command>`)
- Tests: passed (`<command>`)
- Typecheck: passed/skipped
```

**If failures require code or config changes**, stop and present:

```markdown
## Dependency update — approval needed

Packages were updated and installed, but verification failed.

### Updated packages
[table]

### Failures
- `<command>`: [error summary]

### Proposed fixes (not applied)
1. [specific file/change and why]
2. ...

Reply with which fixes to apply, or how you'd like to proceed.
```

Wait for explicit user approval before making any non-dependency changes.

## Constraints

- Never downgrade a dependency to make tests pass without asking
- Never disable lint rules, skip tests, or modify CI to greenwash failures
- Never commit unless the user asks
- Never push unless the user asks
- If a major version bump has breaking changes, note them in the report even when tests pass
- For monorepos, clarify whether to update root only or all workspaces — default to updating all workspace packages

## Multi-ecosystem repos

If a repo has multiple ecosystems (e.g. `package.json` + `Cargo.toml`), update each and verify each independently. Report per ecosystem.
