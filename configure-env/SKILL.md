---
name: configure-env
description: >-
  Audit a repository's environment variable usage and deployment targets,
  research up-to-date official documentation for its idiomatic typed env
  validator and secret manager (such as @t3-oss/env-nextjs + Zod,
  pydantic-settings, Doppler, 1Password CLI, or Infisical), confirm preferences
  with the user, wire build-time/startup validation and CI-safe scripts, add
  env validation unit tests, and harden .gitignore. Supports polyglot projects
  (JS/TS, Python, Go, Rust). Use when setting up or modernising environment
  variable validation or secret management in any repository. Usage:
  /configure-env
---

# Configure Environment & Secrets

Audit how a repository reads environment variables and deploys to production, verify current official documentation for its idiomatic typed env validator and secret manager (never relying on model training data), confirm choices with the user, wire fail-fast build/startup validation with CI-safe scripts, prove the schema with unit tests, and harden `.gitignore`.

## Core Principle: Verify Against Live Docs, Never Training Data

Environment validation libraries, schema validators, and secret manager CLIs evolve quickly across major versions (for example, `@t3-oss/env-nextjs` Standard Schema support with Zod v4 `z.url()`, Next.js 16 native `next.config.ts` imports without `jiti`, Doppler `doppler.yaml` setup syntax, `pydantic-settings` v2).

- **Always consult live official documentation** (web search and any workspace docs MCP servers) before recommending or writing configs.
- **After installing tools**, verify exact exports, options, and CLI flags against the **installed package's `.d.ts` / README or CLI `--help`** for the resolved version.
- **Never copy stale boilerplate** from memory if a newer major version is installed.

## Workflow

Work through these steps in order. Do not install packages or modify project files until the user has confirmed preferences in Step 3.

### 1. Inspect the repository and audit environment usage

Read repository metadata and existing env usage in parallel:

- **Ecosystem & deployment manifests:** `package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml`, `next.config.*`, `vite.config.*`, `drizzle.config.*`, `vercel.json`, `wrangler.*`, `Dockerfile`, `.github/workflows/`.
- **Existing env & secret configs:** `.env.example`, `.gitignore`, `doppler.yaml`, `.infisical.json`, `src/env.*`, or existing config modules.
- **Actual env reads in source code:** search the codebase for `process.env`, `import.meta.env`, `os.environ`, `os.Getenv`, or `std::env::var` to build a complete inventory of required vs. optional variables and client-exposed vs. server-only variables.
- **Test & hook configs:** inspect `vitest.config.*`, `playwright.config.*`, `jest.config.*`, `lefthook.yml` so env validation does not break local/CI tests that run without live secrets.
- **Host CLI availability:** check whether the preferred secret manager CLI (e.g., `doppler --version`, `op --version`, `infisical --version`) is installed locally.

### 2. Research current official documentation

For the detected stack and deployment target, look up **current official documentation**:

1. **Idiomatic typed env validator:**
   - Next.js: `@t3-oss/env-nextjs` + Zod / Standard Schema (`createEnv`, `experimental__runtimeEnv`, `emptyStringAsUndefined`, `skipValidation`, side-effect import in `next.config.ts`).
   - Node/TS APIs or Vite apps: `@t3-oss/env-core` or Zod schema at process entry.
   - Python: `pydantic-settings` (`BaseSettings`).
   - Go: `github.com/caarlos0/env` or `kelseyhightower/envconfig`.
   - Rust: `figment` or `envy` + `serde`.
2. **Secret manager integration & deploy-target compatibility:**
   - Check official docs for local injection (`doppler.yaml` + `doppler run --`, `op run`, `infisical run`) and how the deployment platform (Vercel, Cloudflare, Fly, Docker, GitHub Actions) injects secrets so build scripts do not fail when the secret-manager CLI is absent on the build image.

### 3. Present recommendations and confirm preferences

Present a concise, scannable proposal covering:

- **Discovered environment variables:** table or list of every variable found, classified as server-only vs. client-exposed and required vs. optional (with proposed validation rules such as URL, min length, enum).
- **Proposed typed env validation:** package to install, schema file location (e.g. `src/env.ts`), fail-fast build/startup entry point (e.g. `import "./src/env"` in `next.config.ts`), and which raw `process.env` reads will be refactored to use the typed `env` object.
- **Proposed secret management & scripts:**
  - Secret manager config (e.g., `doppler.yaml` project & default config name) vs. local `.env.local`.
  - **Deploy/CI-safe script split:** wrap local dev & DB CLI scripts (`dev`, `build:local`, `db:*`) with the secret runner (e.g., `doppler run --`) while keeping CI/deploy scripts (`build`, `start`, and a `dev:no-env` for E2E `webServer`) raw so cloud build runners and CI never fail on a missing CLI binary.
  - **Test runner isolation:** pass `SKIP_ENV_VALIDATION=1` (or equivalent) in unit/E2E test runner configs so tests stay zero-secret while dedicated env unit tests verify strict validation.
- **Preferences to confirm before editing:**
  1. Exact required/optional schema rules (and any extra vars to include now).
  2. Secret manager choice, project name, and default local config name (e.g., `dev` vs `dev_personal`).
  3. Whether to keep `.env.example` as a non-secret reference file or remove it.

Wait for the user's confirmation before installing packages or editing files.

### 4. Install validator, write schema, and refactor env reads

1. Install the approved validation package using the repo's package manager (respecting workspace/catalog policies if present) and verify its installed `.d.ts` / README.
2. Create the typed env module (e.g. `src/env.ts`) with `emptyStringAsUndefined: true` and `skipValidation` escape hatch for CI/Docker/tests.
3. Wire build-time or startup validation (e.g. `import "./src/env";` at the top of `next.config.ts`).
4. Refactor raw `process.env` reads across application code to use the typed `env` object, removing redundant manual `if (!var) throw` checks. Keep standalone CLI configs (like `drizzle.config.ts`) decoupled when they only need a subset of env vars.

### 5. Configure secret management, scripts, tests, and `.gitignore`

1. Create the secret manager config (e.g. `doppler.yaml` — containing zero secrets, only project/config mapping) and update project scripts (`dev`, `dev:no-env`, `build:local`, `db:*`, keeping `build` and `start` CI/deploy-safe).
2. Update test runner configs (`vitest.config.*`, `playwright.config.*`, etc.) so non-env tests continue to run cleanly without live secrets.
3. Add unit tests for the env schema covering:
   - Valid configuration and optional variables
   - Missing or malformed required variables (failing fast)
   - Empty-string handling (`emptyStringAsUndefined`)
   - `SKIP_ENV_VALIDATION` escape hatch
   - **Never put strings that look like real secrets in test fixtures** — construct dummy values safely (e.g., `"a".repeat(32)`) so secret scanners (`betterleaks`, `gitleaks`) stay green.
4. Harden `.gitignore` with `.env*` + `!.env.example` (if keeping `.env.example` as a reference) and add a brief top comment in `.env.example` pointing to the secret manager.

### 6. Verify fail-fast validation, tests, and hooks

1. **Prove build/startup validation fails fast:** run the build/startup command *without* required env vars and confirm it exits non-zero with a clear validation error listing missing variables.
2. **Prove escape-hatch / valid build succeeds:** run with `SKIP_ENV_VALIDATION=1` (or valid env) and confirm the build passes cleanly.
3. Run the full test suite (unit, component, E2E) and quality/hook checks (`format:check`, `lint`, `typecheck`, `lefthook run pre-push`).
4. Post a concise summary with clickable links, verification results, and offer to commit without committing unprompted.

## Rules

- **Never rely on training data for validator APIs or secret-manager flags** — verify against live docs and installed package types/`.d.ts`/`--help`.
- **Never install packages or modify files** before the user confirms preferences in Step 3.
- **Never commit secrets or realistic-looking secret literals** (even in tests or examples).
- **Never break cloud deploy or CI builds** by wrapping CI/platform build scripts in a local-only secret CLI binary.
- **Never commit or push** without explicit user confirmation.
