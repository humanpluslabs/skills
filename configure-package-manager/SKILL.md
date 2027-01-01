---
name: configure-package-manager
description: >-
  Audit a repository's package manager, dependency pinning, supply-chain
  policies, and .gitignore, research current official documentation for the
  installed package manager version, confirm opinionated defaults with the user,
  and configure strict catalogs, exact version pinning, unused-entry pruning,
  supply-chain hardening, and stack-tailored .gitignore rules. Supports polyglot
  projects (pnpm, npm, bun, yarn, uv, poetry, cargo, go). Use when hardening
  dependency management or repo hygiene in any repository. Usage:
  /configure-package-manager
---

# Configure Package Manager & Repo Hygiene

Audit a repository's package manager configuration, lockfile, supply-chain settings, and `.gitignore`, verify current official documentation for the exact installed package manager major version (never relying on model training data), confirm opinionated defaults with the user, migrate dependencies cleanly with zero unintended upgrades, and harden `.gitignore` without adding unrelated framework noise.

## Core Principle: Verify Against Live Docs AND Live CLI Output

Package manager config keys change rapidly across minor and major releases (for example, pnpm 12 deprecating `cleanupUnusedCatalogs` and `catalogPrune` in favor of `catalog.unused: prune` + `catalog.entries`, pnpm 11+ replacing `onlyBuiltDependencies` with `allowBuilds`, `minimumReleaseAge`, `blockExoticSubdeps`, `uv` lockfile policies, `cargo` resolver v3).

- **Always consult live official documentation** before proposing config keys.
- **Always inspect the actual CLI output** when running install/sync commands — if the installed version emits a deprecation warning for a setting, migrate immediately to the non-deprecated syntax and re-verify zero warnings.

## Workflow

Work through these steps in order. Do not modify manifests, lockfiles, or `.gitignore` until the user has confirmed preferences in Step 3.

### 1. Inspect the repository, package manager, and `.gitignore`

Read repository metadata in parallel:

- **Package manager manifests & configs:**
  - JS/TS: `package.json` (`packageManager`, `devEngines`, `engines`, `dependencies`, `devDependencies`), `pnpm-workspace.yaml`, `.npmrc`, `bunfig.toml`, `.yarnrc.yml`, and lockfiles (`pnpm-lock.yaml`, `package-lock.json`, `bun.lock*`, `yarn.lock`).
  - Python: `pyproject.toml`, `uv.lock`, `poetry.lock`, `.python-version`.
  - Go: `go.mod`, `go.work`.
  - Rust: `Cargo.toml`, `rust-toolchain.toml`, `.cargo/config.toml`.
- **Installed tool versions:** check exact runtime/package-manager versions (`pnpm -v`, `node -v`, `uv --version`, `cargo --version`, `go version`).
- **Existing `.gitignore`:** inspect what is already ignored vs. missing for the repo's actual OS, runtime, framework, test artifacts, and env/secret workflow.

### 2. Research current official documentation

For the detected package manager and its installed major version, look up **current official documentation**:

1. **Centralized dependency catalogs & version pinning:**
   - e.g., pnpm v12+ `catalog.entries`, `catalog.unused: prune`, `catalogMode: strict`, `saveExact: true` (works in both monorepos and single-package repos).
   - Ecosystem equivalents: `uv` workspace/lock pinning, `Cargo.toml` `[workspace.dependencies]`, npm `save-exact`.
2. **Supply-chain hardening & install safety:**
   - Cooldown / release-age gates (e.g., pnpm `minimumReleaseAge`), exotic subdependency blocking (`blockExoticSubdeps`), build-script allowlists (`allowBuilds`), and git-hook lockfile safety (`verifyDepsBeforeRun: warn`).
3. **Runtime / package-manager pinning:**
   - `packageManager` + `devEngines` in `package.json`, `.python-version` / `requires-python`, `rust-toolchain.toml`, `toolchain` in `go.mod`.

### 3. Present recommendations and confirm preferences

Present a concise, scannable proposal covering:

- **Detected package manager & current settings:** exact installed version, existing workspace/rc settings, and number of direct dependencies.
- **Proposed dependency & supply-chain policies:**
  - Catalog & pinning mode (e.g. `catalogMode: strict`, `catalog.unused: prune`, `saveExact: true`, migrating existing `^` ranges to exact resolved versions from the lockfile).
  - Supply-chain hardening settings (`minimumReleaseAge`, `blockExoticSubdeps`, `allowBuilds`, `verifyDepsBeforeRun: warn`, or ecosystem equivalents).
- **Proposed `.gitignore` audit:**
  - List only high-signal additions tailored to this repo's OS, runtime, caches, test outputs, and env files (e.g. `.env*` + `!.env.example`, macOS `._*`/`*.icloud`, `*.log`, `.eslintcache`, Node diagnostic reports).
  - Explicitly skip legacy or unrelated framework noise (Grunt, Bower, Gatsby, Nuxt, SvelteKit, etc. when not used).

Wait for the user's confirmation before editing files.

### 4. Read exact resolved versions and apply configuration

1. **Preserve exact resolved versions:** before pinning or migrating to a catalog, extract the exact currently resolved versions from the lockfile (`pnpm-lock.yaml`, `package-lock.json`, `uv.lock`, `Cargo.lock`) so the migration introduces **zero unintended package upgrades**.
2. Update the workspace/package-manager config (`pnpm-workspace.yaml`, `.npmrc`, `pyproject.toml`, etc.) with the approved policies and sorted catalog entries.
3. Update `package.json` (or workspace manifests) to reference `"catalog:"` (or the ecosystem equivalent).
4. Apply the approved `.gitignore` additions cleanly without duplicating existing entries.

### 5. Sync lockfile and verify zero warnings or regressions

1. Run the package manager install/sync command (e.g. `pnpm install`) and verify:
   - **Zero deprecation warnings** (if the installed version warns on any key, update to the current syntax immediately and re-run).
   - **Zero unintended dependency upgrades** (`Already up to date` or lockfile diff shows specifier changes only).
2. Run the repo's verification suite (`format:check`, `lint`, `typecheck`, `test`, and `lefthook run pre-push` if configured) to confirm nothing broke.
3. Check `git status --short` and `git diff --stat` to confirm only intended files changed.
4. Post a concise summary with clickable links, verification results, and offer to commit without committing unprompted.

## Rules

- **Never rely on training data for package manager config keys** — verify against live docs and check live CLI output for deprecation warnings.
- **Never introduce unintended dependency upgrades** during a policy/catalog migration — always pin to the exact versions already resolved in the lockfile.
- **Never paste bloated generic `.gitignore` templates** containing unrelated frameworks or legacy build tools; keep `.gitignore` lean and matched to the actual repo.
- **Never install packages or modify files** before the user confirms preferences in Step 3.
- **Never commit or push** without explicit user confirmation.
