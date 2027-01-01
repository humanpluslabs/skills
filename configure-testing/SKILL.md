---
name: configure-testing
description: >-
  Audit a repository's language, framework, and architecture, research
  up-to-date official testing documentation, confirm a right-sized testing
  pyramid with the user, and configure fast, deterministic, agent-friendly
  unit, component, and end-to-end tests with baseline smoke tests and git hook
  integration. Supports polyglot projects (JavaScript/TypeScript web apps,
  APIs, libraries, Python, Go, Rust, and monorepos). Use when setting up or
  modernising a test suite so humans and agents can validate work against
  stated goals. Usage: /configure-testing
---

# Configure Testing

Audit a repository's stack and architecture, verify current official documentation for each testing layer (never relying on model training data), confirm a right-sized testing pyramid with the user, install and configure the chosen runners, prove every layer with real baseline tests against existing code, and wire fast checks into project scripts and git hooks.

## Core Principles

### 1. Verify Against Live Docs, Never Training Data

Test runner configuration formats, browser providers, peer requirements, and Node/runtime minimums change across major versions (for example, Vitest 5 `test.projects` and `@vitest/browser-playwright`, Playwright BDD v10 `defineBddConfig`, Next.js 16 local testing guides in `node_modules/next/dist/docs/`, `pytest` `pyproject.toml` native config).

- **Always consult live official documentation** (local framework docs inside `node_modules` where present, web search, and any repo MCP docs servers) before recommending or writing configs.
- **After installing tools**, verify exact exports, config keys, and CLI flags against the **installed package's own README, `.d.ts` types, or `--help` output** for the resolved version.
- **Never copy stale boilerplate** from memory if a newer major version is installed.

### 2. Optimize for Agent & CI Ergonomics

Tests exist so both humans and coding agents can validate work quickly and unambiguously against stated goals:

- **Non-interactive defaults:** the primary `test` script must run once and exit with a clear status code (e.g. `vitest run`, never watch mode by default; Playwright HTML reporters configured with `{ open: "never" }` so runs never hang waiting for a browser/server).
- **Layered feedback speed:** separate fast pure unit tests (milliseconds) from browser component tests (seconds) and full E2E tests (seconds–minutes), with a single command to run any layer or a single file.
- **Right tool per layer:**
  - **Unit / domain logic:** run in the native runtime (`node`, `python`, `go test`, `cargo test`) with zero DOM overhead.
  - **UI component tests (web apps):** prefer real-browser component testing (e.g. Vitest Browser Mode with Playwright provider + framework renderer like `vitest-browser-react`) over simulated DOMs (`jsdom`/`happy-dom`) so CSS, layout, design tokens, and real browser events are verified accurately.
  - **End-to-end / acceptance tests (web apps & full-stack):** run against the real app server (e.g. Playwright), and offer BDD/Gherkin (`playwright-bdd`) when plain-text `Given / When / Then` specs are valuable as living acceptance criteria, plus automated accessibility checks (`@axe-core/playwright`) where UI accessibility matters.
  - **Libraries, CLIs, and backend services:** skip browser layers entirely; focus on fast unit tests, contract/integration tests, and ephemeral DB/container strategies only when needed.

## Workflow

Work through these steps in order. Do not install packages or modify project files until the user has confirmed preferences in Step 3.

### 1. Inspect the repository, stack, and runtime

Read repository metadata and existing configs in parallel:

- **Ecosystem manifests, runtimes, and package managers:**
  - JS/TS: `package.json`, lockfiles (`pnpm-lock.yaml`, `package-lock.json`, `yarn.lock`, `bun.lock*`), `pnpm-workspace.yaml`, `tsconfig.json`, `next.config.*`, `vite.config.*`, `turbo.json`, and installed Node version (`node -v`).
  - Python: `pyproject.toml`, `uv.lock`, `poetry.lock`, `pytest.ini`.
  - Go: `go.mod`, `go.work`.
  - Rust: `Cargo.toml`.
  - Other: `Makefile`, `justfile`, `.github/workflows/`.
- **Existing test, quality, and hook configs** (so nothing is duplicated or broken):
  - Tests: `vitest.config.*`, `jest.config.*`, `playwright*.config.*`, `cypress.config.*`, `tests/`, `e2e/`, `__tests__/`.
  - Quality & ignores: `eslint.config.*`, `.prettierignore`, `.gitignore`, `lefthook.yml`, `.husky/`.
- **Representative source files:** inspect a few real source modules (e.g., a pure helper/domain module, a UI component, and an entry route/endpoint) so Step 6 baseline tests exercise real project code rather than toy placeholders.

### 2. Research current official documentation

For the detected stack and project type, look up **current official documentation**:

1. **Framework testing guide:** check what the framework itself recommends for its installed major version (e.g., `node_modules/next/dist/docs/app/guides/testing/` for Next.js — noting boundaries such as async Server Components belonging in E2E rather than unit/component runners).
2. **Unit, component, and E2E runners:** verify the latest major-version config syntax, plugin setup (e.g., Tailwind CSS v4 `@tailwindcss/vite` + `@vitejs/plugin-react` for browser component tests), and runtime requirements.
3. **Optional DX layers:** if relevant to the repo, verify current docs for BDD (`playwright-bdd`), accessibility testing (`@axe-core/playwright`), coverage providers (`@vitest/coverage-v8`, `coverage.py`), or DB isolation.

### 3. Present recommendations and confirm preferences

Present a concise, scannable proposal tailored to the detected project type:

- **Detected stack & runtime:** languages, frameworks, package manager, runtime version, and any existing test/hook configs found.
- **Proposed testing pyramid:** exact layers recommended for this repo (omitting layers that do not fit, e.g., no browser E2E for a pure CLI or library) with file-naming conventions:
  - Example for a full-stack web app:
    1. **Unit / domain logic** (`src/**/*.test.ts` — Vitest Node environment + coverage)
    2. **Component tests** (`src/**/*.browser.test.tsx` — Vitest Browser Mode with Playwright Chromium, or framework equivalent; zero `jsdom`/`happy-dom`)
    3. **E2E & accessibility** (`e2e/` — Playwright, optionally with `playwright-bdd` Gherkin features + `@axe-core/playwright`, targeting the project's actual desktop/mobile breakpoints)
- **Preferences to confirm before installing:**
  1. **Runner / layer choices** (e.g., Vitest Browser Mode vs. Playwright CT, whether to include BDD/Gherkin and accessibility checks).
  2. **Browser engines** (e.g., Chromium-only locally for speed vs. Chromium + WebKit/Firefox).
  3. **Git hook integration** (recommended default: fast unit tests only on `pre-push`, keeping browser component and E2E tests as explicit scripts / CI).

Wait for the user's confirmation before installing packages or editing files.

### 4. Install tooling and verify resolved versions

1. Install approved tools using the repo's package manager and respect workspace policies (`pnpm-workspace.yaml` `minimumReleaseAge`, `allowBuilds`, `catalogMode`, `uv`, `poetry`, etc.).
2. Install any required browser binaries (e.g., `pnpm exec playwright install chromium`).
3. **Post-install doc verification:** check the exact installed versions and read the installed package READMEs / `.d.ts` / `--help` to confirm every config option, export name, and CLI flag matches the resolved version.

### 5. Write configuration files, scripts, ignores, and hooks

Create or update the approved configuration files:

- **Test runner configs:**
  - Unify Node unit and browser component tests in a single config where supported (e.g., Vitest `test.projects` with shared path aliases `@/*` and global CSS imported in the browser setup file so design tokens render accurately).
  - Configure E2E `webServer` with `reuseExistingServer: !process.env.CI`, `localhost` (matching dev-server origin expectations to avoid cross-origin dev warnings), and non-blocking reporters (`{ open: "never" }`).
- **Project scripts (`package.json`, `Makefile`, `justfile`, or `pyproject.toml`):**
  - Provide clear, non-interactive commands: `test` (fast unit default), `test:unit`, `test:unit:watch`, `test:component` (if applicable), `test:e2e` (if applicable), `test:coverage`, and `test:all`.
- **Ignore generated artifacts:** add test outputs and caches (e.g., `.features-gen/`, `coverage/`, `playwright-report/`, `test-results/`, `.pytest_cache/`) to `.gitignore`, formatter ignores (`.prettierignore`), and linter ignores (`eslint.config.*`) so test runs never pollute git status or break lint/format checks.
- **Git hooks (if approved):** add the fast unit test job to `lefthook.yml` `pre-push` (or existing hook runner) and re-run `lefthook install` so hooks stay synced.
- **Agent instructions (`AGENTS.md` / `CLAUDE.md`):** add a concise `## Testing` section documenting the configured test layers, file-naming conventions, explicit guardrails (e.g., no `jsdom` / Testing Library when using real-browser component tests), and validation commands so future agents write tests in the right layer without guessing. If newly added test frameworks publish official agent skills (e.g., `playwright-bdd`), note that `/configure-agent-tooling` can install them.

### 6. Write real baseline tests for every configured layer

Write at least one meaningful, deterministic baseline test per configured layer against **real code already in the repository**:

- **Unit layer:** test a real helper, validator, or domain module (including error/edge cases) with clean env/state restoration in `afterEach`.
- **Component layer (if configured):** mount a real component in Chromium, assert semantic roles/visible content, and verify that real styling/design tokens compile and apply (e.g., computed style check).
- **E2E layer (if configured):** load a real route across the configured viewports, assert visible user-facing goals (and zero WCAG AA violations if Axe is enabled).

Avoid trivial `expect(true).toBe(true)` placeholders — baseline tests should prove that path aliases, TypeScript compilation, CSS/design tokens, app server startup, and assertions all work end-to-end.

### 7. Run the full verification suite and summarize

1. Run every configured test layer end-to-end:
   - Unit tests (`test:unit`)
   - Component tests (`test:component`, if configured)
   - E2E tests (`test:e2e`, if configured)
   - Coverage report (`test:coverage`)
2. Run the repo's existing quality checks to confirm zero regressions:
   - Typechecker (`typecheck` or equivalent)
   - Linter with zero warnings (`lint`)
   - Formatter check (`format:check`)
   - Git hook dry-run (`lefthook run pre-push`, if hooks were updated)
3. Inspect logs for subtle warnings (such as dev-server cross-origin warnings, deprecated config keys, or unignored generated artifacts) and fix them before finishing.
4. Post a concise summary covering:
   - Files created or updated (with clickable links) and exact tool versions installed.
   - Available test commands and what each layer validates.
   - Verification results across all test layers, quality checks, and hooks.
5. **Do not commit or push** without explicit user confirmation. When asked to commit, split changes into logical commits (e.g., testing configuration/dependencies, baseline tests, hook/ignore updates).

## Rules

- **Never rely on training data for config syntax, exports, or CLI flags** — verify against live official docs before writing configs and against installed package docs/`.d.ts`/`--help` after installation.
- **Never install packages or modify files** before the user confirms the proposed testing pyramid in Step 3.
- **Never leave interactive watch modes or blocking HTML report servers as the default `test` command** — agents and CI must get deterministic exit codes.
- **Never leave generated test artifacts (`coverage/`, `playwright-report/`, `.features-gen/`, `test-results/`) unignored** by git, linters, or formatters.
- **Always prove every configured layer with a real passing test** against existing repository code before declaring setup complete.
- **Never commit or push** without explicit user confirmation.
