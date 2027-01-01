---
name: configure-agent-tooling
description: >-
  Audit a JavaScript/TypeScript project's package.json dependencies and
  devDependencies, discover official MCP servers and agent skills for those
  packages, and configure them at the project level for the user's chosen AI
  coding tools (Antigravity, Claude Code, Cursor, VS Code). Use when setting up
  or refreshing project-level AI tooling, MCP docs servers, or vendor skills
  for a repo's stack. Usage: /configure-agent-tooling
---

# Configure Agent Tooling

Audit a JavaScript/TypeScript repository's `package.json`, find official MCP servers and agent skills for its `dependencies` and `devDependencies`, present a concise recommendation report for approval, and configure the approved tooling at the project level.

## Workflow

Work through these steps in order. Do not install skills or write MCP configs until the user has approved the audit recommendations in Step 4.

### 1. Ask which AI coding tools to configure

Before making assumptions, check what agent config files already exist in the repo (in parallel with Step 2's read) and **ask the user which AI coding tools they want configured** for this run:

- **Antigravity (`agy`)** — `.agents/plugins/<name>/mcp_config.json` + `.agents/skills/`
- **Claude Code** — `.mcp.json` + `.claude/skills` symlink to `../.agents/skills`
- **Cursor** — `.cursor/mcp.json`
- **VS Code** — `.vscode/mcp.json`

Mention any existing config files found in the repo so the user can see what is already set up.

### 2. Inspect `package.json` and existing agent configs

Read in parallel:

- Root `package.json` (`dependencies`, `devDependencies`, `scripts`, `packageManager`, `devEngines`).
- If this is a workspace/monorepo (`pnpm-workspace.yaml` or `workspaces` in root `package.json`), scan workspace `package.json` files to collect the union of key framework/platform dependencies (skip `node_modules/`).
- Existing agent configs so nothing is duplicated:
  - `.agents/plugins/` and `.agents/skills/`
  - `.mcp.json` and `.claude/` (check whether `.claude/skills` is already a symlink to `../.agents/skills`)
  - `.cursor/mcp.json` and `.vscode/mcp.json`
  - `AGENTS.md` and `CLAUDE.md` (note what stack guidance is already documented)

Detect the repo's package manager (`pnpm`, `npm`, `yarn`, or `bun`) from `devEngines.packageManager`, `packageManager`, or lockfiles so both skill CLI commands and any stdio MCP server configs use the right runner (e.g., `pnpm dlx` vs `npx`).

### 3. Research official agentic configs per dependency group

Group related packages by framework, platform, or vendor rather than searching every package individually (for example, `astro` + `@astrojs/*` → Astro; `@cloudflare/*` + `wrangler` + `cf` → Cloudflare; `react` + `react-dom` → React).

Skip low-level build internals, type-only packages (`@types/*`), and static asset/icon packs unless they are a primary framework the user works with directly.

For each uncovered group, search the web for:

1. **Official remote MCP servers** — prioritize official Streamable HTTP (`/mcp`) documentation servers that require no authentication. Note any official API MCP servers that require OAuth as **optional**.
2. **Official agent skills repositories** — e.g., `github.com/<vendor>/skills` installable via the `skills` CLI (`skills.sh`).
3. **Community skills (optional)** — only mention well-known community skill packs when no official skill exists, and clearly label them as community/optional.

Verify exact MCP URLs and transport types from official docs before recommending them — never guess an endpoint URL.

### 4. Present the audit and wait for approval

Present a scannable report grouped into three sections:

- **Already covered** — dependencies that already have active MCP servers, skills, or dedicated rules in the repo.
- **Recommended additions** — official no-auth docs MCP servers and official vendor skill repos matching the stack (include exact URLs/repos and why each is relevant to this repo).
- **Optional / skip for now** — OAuth-gated API MCP servers, community skills, or dependencies only pulled in transitively / indirectly (explain why they can be skipped).

Ask the user which recommended items they want installed and wait for their confirmation before modifying any files.

### 5. Configure approved MCP servers (project-level)

Write or merge only the user-approved MCP servers for each tool selected in Step 1:

- **Antigravity (`agy`):** Create one workspace plugin per MCP server under `.agents/plugins/<server-name>/` so each server can be toggled independently:
  - `.agents/plugins/<server-name>/plugin.json`:
    ```json
    {
      "name": "<server-name>"
    }
    ```
  - `.agents/plugins/<server-name>/mcp_config.json`:
    ```json
    {
      "mcpServers": {
        "<server-name>": {
          "url": "<streamable-http-url>"
        }
      }
    }
    ```
  - Note: Antigravity uses Streamable HTTP `url` and does **not** load root `.mcp.json`.

- **Claude Code:** Add or merge entries into root `.mcp.json` under `"mcpServers"` (preserving any existing servers):
  ```json
  {
    "mcpServers": {
      "<server-name>": {
        "type": "http",
        "url": "<streamable-http-url>"
      }
    }
  }
  ```

- **Cursor:** Add or merge entries into `.cursor/mcp.json` under `"mcpServers"` using `{ "type": "http", "url": "<url>" }`.

- **VS Code:** Add or merge entries into `.vscode/mcp.json` under `"servers"` using `{ "type": "http", "url": "<url>" }` (preserving any existing format).

- **Stdio MCP servers (`command` / `args`):** When a server is distributed as an npm package rather than a Streamable HTTP endpoint, **match the repo's package manager** instead of blindly copying `npx` from upstream docs (`npm` 11+ aborts with `EBADDEVENGINES` when `npx` runs inside a workspace whose `package.json` enforces `devEngines.packageManager` for `pnpm`, `yarn`, or `bun`):
  - `pnpm`: `"command": "pnpm"`, `"args": ["--silent", "dlx", "<pkg>"]` (`--silent` prevents `pnpm` output from polluting the MCP stdio stream)
  - `bun`: `"command": "bunx"`, `"args": ["<pkg>"]`
  - `npm`: `"command": "npx"`, `"args": ["-y", "<pkg>"]`

### 6. Install approved agent skills selectively

For each approved skills repository:

1. **List available skills first** — never install an entire vendor monorepo blindly:
   ```sh
   pnpm dlx skills add <repo-url> --list
   ```
   (Use `npx skills add ...` if the project uses `npm`.)
2. **Filter to relevant skills** — pick only the skills that directly match the repo's `package.json` dependencies, scripts, and runtime target. Skip unrelated products/frameworks in multi-skill repos.
3. **Install into `.agents/skills/`** using explicit `--skill <name>` flags:
   ```sh
   pnpm dlx skills add <repo-url> --skill <skill-a> --skill <skill-b> -y
   ```
4. **Keep Claude Code skills symlinked** (when Claude Code is selected):
   - `.agents/skills/` is the single source of truth.
   - Ensure `.claude/skills` is a directory symlink pointing to `../.agents/skills`:
     ```sh
     mkdir -p .claude && ln -s ../.agents/skills .claude/skills
     ```
   - If `.claude/skills` is already a symlink to `../.agents/skills`, no action is needed — newly installed skills are automatically visible.
   - If `.claude/skills` exists as a real directory with files inside, **stop and ask the user** before migrating or replacing it.

### 7. Verify and summarize

1. Run `git status -s` to review all added/modified files (including any `skills-lock.json`).
2. Post a concise summary listing:
   - MCP servers configured and which tool config files were updated.
   - Skills installed (and why unrelated skills from multi-skill repos were skipped).
   - How to verify connectivity (e.g., run `/mcp` in Antigravity CLI or Claude Code, or restart the session if a newly added plugin isn't loaded yet).
3. Offer to commit the changes cleanly, but **do not commit or push** unless the user asks.

## Rules

- **Never guess MCP URLs or skill names** — always verify via web search and `skills add --list`.
- **Never bulk-install unrelated skills** from large vendor repos; keep `.agents/skills/` lean and matched to the project's actual dependencies.
- **Always preserve existing entries** when editing `.mcp.json`, `.cursor/mcp.json`, or `.vscode/mcp.json`.
- **Match the repo's package manager for stdio MCP servers** — use `pnpm --silent dlx` / `bunx` instead of `npx` in non-npm repos so `devEngines.packageManager` does not trigger `EBADDEVENGINES`.
- **Never commit or push** without explicit user confirmation.
