---
tags: [resource, template]
---

# Project Setup Blueprint

_Follow this template when user says "set up a project" or similar. Keeps AI context tight and consistent across any AI coding tool._

## File Format

| Tool | Reads |
|------|-------|
| Claude Code | `CLAUDE.md` (root or .claude/) |
| OpenCode | `AGENTS.md` (primary), also `CLAUDE.md` |
| Codex | `AGENTS.md` |
| Cursor | `.cursorrules`, also `CLAUDE.md` |

**Recommendation:** Create `CLAUDE.md` as source of truth (cross-platform standard). If project targets OpenCode/Codex specifically, also create `AGENTS.md` with same content. For simplicity, `CLAUDE.md` alone covers Claude Code + OpenCode.

## Setup Sequence

### Step 1 — Init
- Run platform's `/init` or manually create `CLAUDE.md` in project root
- Fill starter template below

### Step 2 — Verify commands
- Run build, test, lint, dev — confirm all work
- Fix any issues before starting feature work

### Step 3 — Lock conventions
- Add project-specific rules. Document gotchas: things already decided against, landmines
- If monorepo: consider subdirectory `CLAUDE.md` files per package (loaded on demand)

### Step 4 — Ignore file
- Ignore file for platform (`.claudeignore` for Claude Code, AGENTS.md conventions for OpenCode)
- Exclude: node_modules/, dist/, build/, .next/, .env*, coverage/, *.log, *.lock
- Prevents context window saturation

### Step 5 — Safety
- Deny access to .env files, credentials, destructive shell commands
- Use `.claude/settings.json` permissions.deny for Claude Code

### Step 6 — Skills (optional)
- If project has domain-specific procedures (DB migration, deploy, audit), create skill files
- Loaded on demand — keeps CLAUDE.md lean

## CLAUDE.md Template

```markdown
# Project: [Name]

[1-2 sentence purpose]

## Tech Stack
- [Language/Framework] [version]
- [Database/ORM] [version]
- [Major deps]

## Directory Map
- `src/components/` — Reusable UI (PascalCase)
- `src/app/api/` — REST endpoints (kebab-case)
- `src/lib/` — Shared utilities
- `tests/` — Test files

## Commands
- Dev: `[exact command]`
- Test: `[exact command]`
- Lint: `[exact command]`
- Build: `[exact command]`
- Typecheck: `[exact command]`

## Code Rules
- [Naming conventions]
- [Import patterns]
- [Error handling]
- [Component patterns]

## Safety Boundaries
- NEVER [thing to never do]
- NEVER [another thing]
```

## Key Principles

| Principle | Why |
|-----------|-----|
| CLAUDE.md < 100 lines | Longer files dilute attention, waste tokens |
| Behavior-changing rules only | Skip descriptions, aspirations, inferred facts |
| Exact commands | Lets AI run them without asking |
| Safety boundaries explicit | Prevents common costly mistakes |
| Ignore file | Noisy context = worse answers |
| Skills for deep dives | Domain logic loaded only when needed |

## Anti-Patterns to Avoid

- **No CLAUDE.md** — starts from zero every session, worst failure
- **Huge CLAUDE.md** (500+ lines) — context diluted, rules ignored
- **Secrets in instructions** — use permissions deny instead
- **No ignore file** — pays tokens for node_modules noise
- **Conflicting rules** — AI picks arbitrarily, inconsistent output
- **No test commands** — AI can't verify own changes
- **No safety boundaries** — AI may suggest already-rejected approaches

## Sources

- Architect's Blueprint: Engineering High-Performance Claude Code Environments
- Claude Code docs (code.claude.com): Best Practices, Memory, Large Codebases
- OpenCode docs (opencode.ai): Rules, Configuration
- Multiple practitioner guides (2026)
