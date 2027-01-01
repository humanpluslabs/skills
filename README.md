# Agent Skills

Agent skills are reusable workflows defined in `SKILL.md` files that Claude Code
loads to perform specific development tasks.

This repository centralizes both our in-house workflows and curated third-party
skills, giving projects a consistent place to discover and install the tools used
across planning, implementation, and supporting development work.

## In-House

Install `pnpm` first so that `pnpx` is available, then add the in-house skills to
a project configured for Claude Code:

```bash
pnpx skills@latest add humanpluslabs/skills --agent claude-code
```

### Planning → implementation pipeline

Four skills chain a problem all the way to committed code, starting from whatever
states it — an Asana task, a GitHub issue, or a description typed into the prompt:

```
/start-planning-conversation      read the source + interview to agreement
      ↓
/create-plans-from-conversation   capture + split into self-contained plans
      ↓  (one plan at a time)
/create-prd-from-plan             plan → prd.md + conventions.md
      ↓  (loop until milestones done)
/implement-prd                    next milestone → code, one per session
```

`start-planning-conversation` owns the opening interview itself. Once it has read
the source and scanned the repo, it works through the material decision tree to
agreement without requiring another interview skill.

| Skill                            | What it does                                                                                                                                                                                                       |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `start-planning-conversation`    | Reads the problem source — an Asana task, a GitHub issue, or a description typed into the prompt — grounds it in the repo, then runs a self-contained decision-tree interview to a shared understanding. Conversation only — no plans, no code. |
| `create-plans-from-conversation` | Turns the design decisions in a conversation into one or more self-contained plan files under `docs/plans/`, each shaped to feed `/create-prd-from-plan`. Produces plans only — no PRDs, no code.                  |
| `create-prd-from-plan`           | Turns a plan into an agent-executable PRD (`prd.md`) plus a per-PRD `conventions.md`, breaking work into self-contained milestones a fresh session can implement. Documents only.                                  |
| `implement-prd`                  | Implements the next incomplete milestone from a PRD — one milestone per session, commit when green, no auto-push.                                                                                                  |

### Utilities

| Skill                     | What it does                                                                                                                                                                                              |
| ------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `commit`                  | Creates a conventional commit message for staged changes.                                                                                                                                                 |
| `configure-agent-tooling` | Audits a JS/TS project's `package.json` dependencies, discovers official MCP servers and agent skills for the stack, and configures approved tooling at the project level for chosen AI coding tools.     |
| `configure-ci`            | Audits a repository's stack, quality checks, test layers, build/env setup, and secret scanning, verifies live CI docs and exact release commit SHAs, confirms a tailored CI job graph, and configures fast, parallel, supply-chain-hardened workflows, reusable setup actions, and Dependabot updates with local validation. |
| `configure-code-quality`    | Audits any repository's stack, looks up up-to-date official docs for its idiomatic linter, formatter, and hook runner, and configures Lefthook, linting, formatting, `.editorconfig`, and optional VS Code settings. |
| `configure-env`             | Audits a repository's environment variable usage and deployment targets, verifies live docs for typed env validation and secret management (e.g. `@t3-oss/env-nextjs`, `pydantic-settings`, Doppler), wires fail-fast validation and CI-safe scripts, adds env unit tests, and hardens `.gitignore`. |
| `configure-package-manager` | Audits a repository's package manager, lockfile, and `.gitignore`, verifies live docs and CLI output for strict catalogs, exact pinning, unused-entry pruning, and supply-chain policies, migrates with zero unintended upgrades, and hardens `.gitignore`. |
| `configure-testing`         | Audits any repository's stack and architecture, verifies current official testing docs, confirms a right-sized agent-friendly testing pyramid (unit, real-browser component, E2E/BDD), installs and configures runners with real baseline tests, and wires fast checks into scripts and git hooks. |
| `create-asana-ticket`     | Creates well-formed Asana tickets using a vertical-slice, outcome-focused template and a confirmation-first workflow.                                                                                     |
| `explain`             | Read-only mode: answers questions about the project without changing anything.                                                                                                                            |
| `init-monorepo`       | Bootstraps a fresh TypeScript pnpm monorepo with the house defaults (Biome, cspell, lefthook, Turbo, CI, and more).                                                                                       |
| `knowledge-catalogue` | Sets up and maintains an agent-loadable Open Knowledge Format catalogue under `docs/knowledge/` for durable implemented conventions, data assets, and operational facts.                                  |
| `pr-review-comments`  | Works through a pasted CodeRabbit review on the current PR: verifies each finding, gates on a verdict table, implements, syncs the knowledge base, then resolves/replies on threads and commits + pushes. |
| `pre-pr-review`       | Runs a Greptile CLI review of the latest committed work against the base branch, briefing the review agent with the plan and PRD behind the work.                                                         |
| `prime`               | Familiarises the agent with the project codebase at the start of a new conversation.                                                                                                                      |

## 3rd Party

Skills from other authors that I find useful.

### Matt Pocock

Variety of skills to aid in the agentic development process

```
pnpm dlx skills@latest add https://github.com/mattpocock/skills --agent claude-code pi
```

### Drizzle

```
pnpm dlx skills@latest add https://github.com/bobmatnyc/claude-mpm-skills --agent claude-code pi
```

### Mastra

```
pnpm dlx skills@latest add https://github.com/mastra-ai/skills --agent claude-code pi
```

### openrouter-typescript-sdk

```
pnpm dlx skills@latest add https://github.com/openrouterteam/agent-skills --agent claude-code pi
```

### Composio

```
pnpm dlx skills@latest add composiohq/skills --agent claude-code pi
```

### Nextjs

```
pnpm dlx skills@latest add https://github.com/vercel-labs/vercel-plugin --agent claude-code pi
```

### Clerk

```
pnpm dlx skills@latest add clerk/skills --agent claude-code pi
```

### Railway

Operate Railway infrastructure — projects, services, databases, deploys, domains, environments and variables, plus querying Railway's docs

```
pnpm dlx skills@latest add https://github.com/railwayapp/railway-skills --skill use-railway --agent claude-code pi
```

### Cmux

```
pnpm dlx skills add https://github.com/manaflow-ai/cmux --agent claude-code pi
```

### ADHD

Parallel divergent ideation — fans thoughts out under different cognitive frames, scores them, prunes the traps, deepens the survivors

```
pnpm dlx skills@latest add https://github.com/UditAkhourii/adhd --agent claude-code pi
```

### advise-project-approach

Researches comparable projects, tradeoffs, costs and failure conditions before it gives build advice — so a recommendation rests on prior art rather than vibes

```
pnpm dlx skills@latest add https://github.com/AaravKashyap12/advise-project-approach --agent claude-code pi
```

### NeuroArxiv

Checks real arXiv prior art before designing a new architecture — papers fetched over HTTP, read in isolation so no source anchors another, converged into one cited recommendation

```
pnpm dlx skills@latest add https://github.com/UditAkhourii/neuroarxiv --agent claude-code pi
```
