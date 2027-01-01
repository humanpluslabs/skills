---
name: configure-code-quality
description: >-
  Audit a repository's language and framework stack, research up-to-date
  official documentation for its idiomatic linter, formatter, and git hook
  runner, and configure Lefthook, linting, formatting, EditorConfig, and
  optional editor settings at the project level. Supports polyglot projects
  (JavaScript/TypeScript, Python, Go, Rust, and mixed-language repos). Use when
  setting up or modernising linting, formatting, or pre-commit/pre-push hooks
  in any repository. Usage: /configure-code-quality
---

# Configure Code Quality

Audit a repository's stack, verify current official documentation for each tool (never relying on model training data), confirm opinionated defaults with the user, and configure Lefthook git hooks, linting, formatting, `.editorconfig`, and optional editor settings.

## Core Principle: Verify Against Live Docs, Never Training Data

Tool configuration formats, CLI flags, preset names, and plugin APIs change across major versions (for example, ESLint v10 native `defineConfig`/`globalIgnores`, Lefthook v2 `jobs:` syntax, `golangci-lint` v2, Ruff config changes, pnpm 11+/12+ workspace settings).

- **Always consult live official documentation** (web search and any workspace docs MCP servers) before recommending or writing configs.
- **After installing tools**, verify exact config keys, presets, and flags against the **installed package's own README, schema, or `--help` output** for the resolved version.
- **Never copy stale boilerplate** from memory if a newer major version is installed.

## Workflow

Work through these steps in order. Do not install packages or modify project files until the user has confirmed preferences in Step 3.

### 1. Inspect the repository and detect the stack

Read repository metadata and existing configs in parallel:

- **Ecosystem manifests & package managers:**
  - JS/TS: `package.json`, lockfiles (`pnpm-lock.yaml`, `package-lock.json`, `yarn.lock`, `bun.lock*`), `pnpm-workspace.yaml`, `tsconfig.json`, `turbo.json`.
  - Python: `pyproject.toml`, `requirements*.txt`, `uv.lock`, `poetry.lock`.
  - Go: `go.mod`, `go.work`.
  - Rust: `Cargo.toml`.
  - Other: `Gemfile`, `Makefile`, `justfile`, CI workflows under `.github/workflows/`.
- **Existing quality & hook configs** (so nothing is duplicated or unexpectedly overwritten):
  - Hooks: `lefthook.yml`, `.lefthook.yml`, `.husky/`, `.pre-commit-config.yaml`.
  - Linters/formatters: `eslint.config.*`, `.eslintrc*`, `prettier.config.*`, `.prettierrc*`, `biome.json`, `ruff.toml`, `.golangci.yml`, `rustfmt.toml`, `.editorconfig`.
  - Editor & git files: `.gitignore`, `.vscode/`.
- **Host CLI availability** for optional tools (e.g. `command -v betterleaks`, `command -v lefthook`) and existing project scripts (`typecheck`, `test`, `build`, `lint`, `format`).
- **Existing conventions & generated paths:** inspect a couple of source files to note current indentation (tabs vs spaces) and identify generated or vendored directories (e.g. `dist/`, `build/`, `.astro/`, `.next/`, `target/`, `.venv/`, generated types, lockfiles, vendored `.agents/skills/`) that linters and formatters should ignore.

### 2. Research current official documentation

For each detected language, framework, and tool, look up **current official documentation** (using web search and any relevant MCP docs servers already configured in the repo):

1. **Framework/ecosystem-recommended linter and formatter** — check what the framework itself officially recommends for its installed major version (e.g., Astro recommends Prettier + `prettier-plugin-astro` and ESLint + `eslint-plugin-astro`, with Biome as an experimental alternative; Python commonly uses Ruff; Go uses `gofmt`/`goimports` + `golangci-lint`; Rust uses `rustfmt` + `clippy`).
2. **Current major-version configuration format** — confirm the exact config filename, export style, preset names, and ignore mechanism for the latest major versions of the chosen tools.
3. **Lefthook v2+ configuration** — verify current `lefthook.yml` syntax (`jobs:`, `glob`, `{staged_files}`, `stage_fixed: true`) and installation method for the repo's ecosystem (devDependency for JS/TS; Homebrew, `go install`, `cargo`, or system binary for non-JS repos).
4. **Plugin compatibility & peer dependencies** — check whether framework plugins (a11y, Tailwind, React, Astro, etc.) support the latest linter major version or require an alternative fork / package-manager override.

### 3. Present recommendations and confirm preferences

Present a concise, scannable summary of:

- **Detected stack:** languages, frameworks, package manager, existing scripts, and any existing quality/hook configs found.
- **What the official docs recommend** for this stack (citing the recommended primary stack and any notable alternative).
- **Proposed opinionated defaults** to confirm before making changes:
  1. **Linter & formatter stack** (recommended primary choice vs. viable alternative).
  2. **Lefthook git hooks:**
     - `pre-commit`: optional secret scanning (`betterleaks` if available), auto-format staged files (`stage_fixed: true`), auto-fix lint with zero warnings (`stage_fixed: true`), and fast staged-file typecheck / affected checks where practical.
     - `pre-push`: full-repo format check, full-repo lint (zero warnings), typecheck, and test suite (when one exists).
  3. **Formatting style & `.editorconfig`:** standard formatter defaults + `.editorconfig` vs. preserving existing template indentation (e.g. tabs).
  4. **Optional extras:** `betterleaks` secret scanning, framework accessibility/extra lint plugins, dead-code auditing, and workspace VS Code/Cursor config (`.vscode/settings.json` + `.vscode/extensions.json`).

Wait for the user's confirmation before installing packages or editing files.

### 4. Install tooling and verify resolved versions

1. Install approved tools using the repo's package manager (or appropriate ecosystem tool manager).
2. Respect package-manager policies and workspace rules:
   - **pnpm:** if `pnpm-workspace.yaml` restricts build scripts (`allowBuilds` in pnpm 11+, `onlyBuiltDependencies` in pnpm 10), allow `lefthook` builds so hook installation works; consider `verifyDepsBeforeRun: warn` so git hook runs do not rewrite lockfiles; use current peer override syntax (`overrides` with `:peer` in pnpm 12+, not deprecated `peerDependencyRules`) if a plugin lags a linter major version.
   - Respect `catalogMode`, `saveExact`, `uv`, `poetry`, or lockfile conventions already in the repo.
3. **Post-install doc verification:** check the exact installed versions and read the installed package READMEs / `--help` / JSON schemas to confirm every config option, preset, and CLI flag conforms to the installed version.

### 5. Write configuration files and project scripts

Create or update the approved configuration files:

- **Formatter & ignore file:** use the current official config format. Ignore build outputs, framework caches, auto-generated files, lockfiles, and vendored third-party directories (such as `.agents/skills/`).
- **Linter config:** use the current official config format, enable strict/type-aware rules where supported cleanly, disable formatting rules that conflict with the formatter (e.g. `eslint-config-prettier/flat` placed last), and enforce **zero warnings** (`--max-warnings 0`, `-D warnings`, or ecosystem equivalent).
- **`.editorconfig`** (if approved): align `indent_style`, `indent_size`, `end_of_line`, `insert_final_newline`, and `trim_trailing_whitespace` (with `trim_trailing_whitespace = false` for `*.md`) with the formatter.
- **Project scripts:** add standard runnable commands (`format`, `format:check`, `lint`, `lint:fix`, etc.) to `package.json`, `Makefile`, `justfile`, or `pyproject.toml`.
- **`lefthook.yml`:**
  - Use Lefthook v2 `jobs:` syntax.
  - Keep `pre-commit` formatting and linting jobs ordered (sequential) when both use `stage_fixed: true` so they do not race on the same staged files.
  - Scope `pre-commit` jobs with `glob` and `{staged_files}` so commits stay fast; run full-repo checks on `pre-push`.
  - If `betterleaks` is enabled and the repo contains placeholder files (e.g., `.env.example`) or vendored third-party docs (e.g., `.agents/skills/`), create a `.betterleaks.toml` (`[extend] useDefault = true` with narrow path allowlists) and pass `--config .betterleaks.toml` in `pre-commit` so local hooks and CI secret scanning share the same config.
  - If the repo uses a tool that emits interactive prompts or telemetry errors in headless/hook environments, configure non-interactive flags.
- **VS Code / Cursor settings** (if approved): add `.vscode/extensions.json` and `.vscode/settings.json` with any framework-specific formatter/linter selectors from the official docs, and un-ignore those specific files in `.gitignore` if `.vscode/*` is ignored.
- **Sync git hooks:** always run `lefthook install` **after** writing `lefthook.yml` (and verify `.git/hooks/pre-commit` and `.git/hooks/pre-push` were created).

### 6. Format the codebase, fix lint issues, and verify end-to-end

1. Run the formatter across the project. Check `git status` to ensure no vendored or generated files were unintentionally reformatted; if any were, add them to the ignore file and restore them.
2. Run the linter and typechecker (and test suite if present).
3. Fix any reported lint issues **without altering runtime behaviour**:
   - Never blindly apply mechanical replacements that change semantics (for example, replacing `str.trim() || fallback` with `??` breaks empty-string fallback; use an explicit length/emptiness check instead).
   - When a rule flags an intentional accessibility or framework pattern (for example, `role="list"` on `<ul>` with `list-style: none` for Safari/VoiceOver), configure the rule's official targeted option rather than disabling the rule globally.
4. Run the full verification suite cleanly with zero warnings:
   - Formatter check (`format:check` or equivalent)
   - Linter (`lint` with zero warnings)
   - Typechecker / tests (if present)
   - `lefthook run pre-push` end-to-end (confirming no lockfile/dependency warnings or missing binaries)

### 7. Summarize and offer logical commits

Post a concise summary covering:

- Files added or updated (with clickable links) and exact tool versions installed.
- Any semantic lint fixes made and why.
- Verification results (format, lint, typecheck/tests, and `lefthook run pre-push`).
- **Do not commit or push** without explicit user confirmation. When the user asks to commit, split changes into logical commits (e.g., tooling config, editor settings, pure formatting pass, and semantic lint fixes) so git history stays clean and easy to review — letting the newly installed `pre-commit` hook validate every commit live.

## Rules

- **Never rely on training data for config syntax or CLI flags** — verify against live official docs before writing configs and against installed package docs/`--help` after installation.
- **Never install packages or modify files** before the user confirms recommendations in Step 3.
- **Never break runtime semantics** to appease a lint rule; inspect the intent of flagged code before changing it.
- **Never leave vendored or generated files dirty** from a formatting pass; ignore them explicitly.
- **Always re-run `lefthook install`** after creating or editing `lefthook.yml`, and test the hooks before finishing.
- **Never commit or push** without explicit user confirmation.
