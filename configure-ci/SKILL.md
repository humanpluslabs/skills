---
name: configure-ci
description: >-
  Audit a repository's language, framework, package manager, quality checks,
  test layers, build/env requirements, and secret scanning setup, research
  current official CI docs and exact release commit SHAs, confirm a tailored
  CI job graph with the user, and configure fast, parallel, supply-chain-hardened
  CI workflows, reusable setup actions, and Dependabot updates with local
  validation. Supports polyglot projects (JavaScript/TypeScript, Python, Go,
  Rust, and monorepos). Use when setting up or modernising CI pipelines in any
  repository. Usage: /configure-ci
---

# Configure CI

Audit a repository's actual stack, scripts, tests, and local hooks, verify current official CI documentation and exact release commit SHAs (never relying on model training data), confirm a right-sized job graph and security posture with the user, write clean modular workflows, and validate them locally with `actionlint`, secret scanning, and the repo's own checks.

## Core Principles

### 1. Verify Live Releases, Inputs, and SHAs — Never Trust Training Data

GitHub Actions major versions, `action.yml` inputs, Node/runner defaults, Dependabot schema keys (such as `cooldown`), and third-party action repo names change frequently and are easy to hallucinate.

- **Always resolve live release tags and exact commit SHAs** (for example, via `gh api repos/<owner>/<repo>/releases/latest` and dereferencing annotated tags to commit SHAs) before pinning any third-party action.
- **Verify that third-party actions actually exist and inspect their `action.yml`** before referencing inputs (for example, confirming whether a tool publishes an official GitHub Action or release binaries with `checksums.txt`, or checking whether `upload-artifact` requires `include-hidden-files: true` for dot-directories like `.next/`).
- **Never guess CLI flags or config syntax** — check `--help` or official docs for every tool invoked in CI.

### 2. Right-Size, Parallelize, and Harden by Default

CI should give fast, deterministic signal without wasting runner minutes or weakening supply-chain security:

- **Mirror what the repo actually has:** only add jobs for checks, build steps, and test layers that exist in the repository (never invent unused steps or force browser E2E onto a library/CLI).
- **Parallelize independent jobs and build once:** run fast checks (formatting, linting, typechecking, unit tests, secret scanning) in parallel; when E2E tests need a production build, build once, upload the build output as a short-lived artifact, and fan out E2E jobs via `needs: [build]`.
- **Eliminate duplication:** extract repeated runtime/package-manager/cache setup into a local composite action (e.g., `.github/actions/setup-*/action.yml`) or reusable template.
- **Supply-chain & runner hygiene:**
  - Pin third-party actions to **full 40-character commit SHAs** with inline version comments (`# vX.Y.Z`) and keep them fresh with `.github/dependabot.yml` (using `cooldown` + grouped PRs).
  - Set least-privilege top-level `permissions` (`contents: read`).
  - Configure `concurrency` to cancel superseded PR runs while **never** cancelling runs on the default branch.
  - Set explicit `timeout-minutes` on every job so hung processes never burn CI quota.
  - Disable local git-hook installers in CI installs (e.g., `LEFTHOOK=0` for Lefthook, `HUSKY=0` for Husky).

## Workflow

Work through these steps in order. Do not create or modify project files until the user has confirmed preferences in Step 3.

### 1. Inspect the repository, stack, and existing checks

Read repository metadata, scripts, and configs in parallel:

- **Ecosystem manifests, runtimes, and package managers:**
  - JS/TS: `package.json` (`scripts`, `packageManager`, `devEngines`, `engines`), lockfiles (`pnpm-lock.yaml`, `package-lock.json`, `yarn.lock`, `bun.lock*`), `pnpm-workspace.yaml`, `tsconfig.json`, `next.config.*`, `vite.config.*`, `turbo.json`, and local runtime version (`node -v`).
  - Python: `pyproject.toml`, `uv.lock`, `poetry.lock`, `.python-version`.
  - Go: `go.mod`, `go.work`.
  - Rust: `Cargo.toml`, `rust-toolchain.toml`.
  - Other: `Makefile`, `justfile`, `Dockerfile`, `vercel.json`, `wrangler.*`.
- **Existing CI, hooks, tests, and env setup:**
  - CI & automation: `.github/workflows/`, `.github/actions/`, `.github/dependabot.yml`, `.gitlab-ci.yml`, `.circleci/`.
  - Local hooks & quality: `lefthook.yml`, `.husky/`, `eslint.config.*`, `.prettierignore`, `ruff.toml`, `.golangci.yml`.
  - Test configs: `vitest.config.*`, `jest.config.*`, `playwright*.config.*`, `pytest.ini` — note any `process.env.CI`-specific behaviour (e.g., `pnpm run start` vs `dev`, reporters, retries, browser engines).
  - Env validation & secrets: `src/env.*`, `.env.example`, `doppler.yaml`, and whether builds support secret-less CI (`SKIP_ENV_VALIDATION=1`) or require injected secrets.
- **Git & local validator availability:** check default branch name, git remote (if any), and local CLI tools (`command -v gh actionlint betterleaks gitleaks`).

### 2. Research current official docs and resolve exact versions

For the chosen CI provider and detected stack:

1. **Resolve exact latest versions and commit SHAs** for every third-party action (e.g., `actions/checkout`, `actions/setup-node`, `actions/cache`, `actions/upload-artifact`, `actions/download-artifact`, `pnpm/action-setup`, `astral-sh/setup-uv`, `actions/setup-go`, `dtolnay/rust-toolchain`) via `gh api` or official release pages.
2. **Verify `action.yml` inputs** for each action to ensure inputs, cache keys, and artifact options match the resolved major version.
3. **Verify secret-scanning and security tools:** confirm whether the repo's scanner (`betterleaks`, `gitleaks`, etc.) has an official action or publishes versioned release binaries with SHA-256 `checksums.txt`, and verify the exact CLI flags (`--redact`, `--no-banner`, `--config`).
4. **Verify caching & browser setup:** check idiomatic caching for the package manager, framework build caches (e.g., `.next/cache`, `.turbo`, `target/`), and browser binaries (e.g., `~/.cache/ms-playwright` keyed on the exact installed Playwright version, while still running `playwright install-deps` for OS libraries).

### 3. Present recommendations and confirm preferences

Present a concise, scannable proposal tailored to the repository:

- **What was found:** detected runtime, package manager, scripts, test layers, env validation mechanism, and local hooks.
- **Proposed CI job graph:** list each job, what it runs, which jobs run in parallel vs. depend on `build`, what gets cached, and which artifacts are uploaded (and when).
- **Preferences to confirm before writing files:**
  1. **CI provider** (default: GitHub Actions, or match existing remote/provider).
  2. **Checks & jobs to include** (fast quality + unit tests, production build + E2E/a11y, browser component tests, secret scanning, optional dependency audit / Dependabot).
  3. **Action pinning strategy** (recommended: full commit SHAs + Dependabot updates; alternative: major version tags).
  4. **Environment variables in CI** (recommended when supported: secret-less CI builds with `SKIP_ENV_VALIDATION=1` if a deployment platform handles production secrets; alternative: injecting secrets via GitHub Secrets / Doppler / OIDC).

Wait for the user's confirmation before creating or editing files.

### 4. Write modular CI configuration

Create or update the approved files:

- **Reusable setup action** (e.g., `.github/actions/setup-<runtime>/action.yml`): installs package manager (reading `packageManager` where supported) and runtime, enables package-manager caching, installs frozen dependencies with git-hook installation disabled (`LEFTHOOK=0`), and optionally installs/caches browser binaries.
- **Main CI workflow** (e.g., `.github/workflows/ci.yml`):
  - Triggers: `push` to default branch, `pull_request` to default branch, and `workflow_dispatch`.
  - Top-level `permissions: contents: read` and `concurrency` cancelling stale PR runs only.
  - Explicit `timeout-minutes` on every job.
  - Parallel fast jobs (`secrets`, `quality`, `test-unit`, `test-component` if applicable) + `build` uploading build output (`include-hidden-files: true` for dot-directories like `.next/`, `retention-days: 1`) + `test-e2e` (`needs: [build]`) downloading the build artifact and uploading HTML reports/traces on failure (`if: ${{ !cancelled() && failure() }}`).
- **Secret-scanner config (if secret scanning is enabled):** if the repo has placeholder files (like `.env.example`) or vendored third-party docs (like `.agents/skills/`), create an explicit scanner config (e.g., `.betterleaks.toml` extending default rules with narrow path allowlists) and pass `--config` consistently in both CI and local git hooks (`lefthook.yml`).
- **Dependabot config** (`.github/dependabot.yml`, if approved): weekly grouped updates for `github-actions` (with `cooldown: default-days: 3`) and any approved package ecosystems.

### 5. Validate workflows and CI commands locally

Before finishing, verify everything that can be validated locally:

1. **Workflow linting:** run `actionlint` (if installed) and fix every reported issue.
2. **Secret scanning against real git history:** run the exact CI secret-scan command locally (with `--redact`) to surface and resolve any historical false positives (such as `.env.example` placeholders or vendored docs) before the first CI run fails on them.
3. **Repo quality & test checks:** run the repo's formatter check (`format:check` — confirming new YAML/TOML files match repo style), linter (`lint` with zero warnings), typechecker (`typecheck`), unit tests (`test:coverage` / `test:unit`), and build/E2E checks where the local environment permits.

### 6. Summarize and offer next steps

Post a concise summary covering:

- Files created or updated (with clickable links) and exact pinned action versions/SHAs.
- The resulting CI job graph (parallel vs. sequential jobs, caching, and artifact retention).
- Local validation results (`actionlint`, secret scan, format/lint/typecheck/tests).
- Recommended repository settings once pushed (e.g., enabling branch protection on `main` requiring the CI jobs to pass).
- **Do not commit or push** without explicit user confirmation.

## Rules

- **Never invent action repository names, inputs, or commit SHAs from memory** — always verify via `gh api` or live official documentation.
- **Never create or modify files** before the user confirms the proposed CI design in Step 3.
- **Never omit least-privilege `permissions`, `concurrency`, or `timeout-minutes`** from GitHub Actions workflows.
- **Always run the exact secret-scan command locally against git history** when adding secret scanning to CI so false positives are caught and cleanly allowlisted upfront.
- **Never leave new CI/config files failing the repo's own formatter or linter.**
- **Never commit or push** without explicit user confirmation.
