# Brain OS — Memory Vault

Persistent memory vault for AI coding assistants. Obsidian-compatible with graph view, wiki links, MOC hubs, and LLM-managed knowledge workflows.

## TL;DR for this AI

- This is a personal knowledge base YOU will maintain as the AI assistant
- The HUMAN reads the vault; YOU write and update it
- Follow the procedures in `Areas/workflows.md` — session startup, ingest, decision recording, safety rules
- Append-only: `Resources/learned-facts.md`, `Resources/decisions.md`, `Resources/patterns.md`, `log.md` — NEVER overwrite these

## Structure

```
brain-os/
├── _MOC.md           # Hub — links everything
├── context.md        # Active session state
├── index.md          # Page catalog
├── log.md            # Session history (append-only)
├── RAW/              # Immutable source documents
├── Projects/         # Active work
├── Areas/            # Ongoing responsibilities (config, tools, preferences, workflows)
├── Resources/        # Reference (learned-facts, decisions, patterns, project-setup-template)
├── Archives/         # Inactive
└── Sessions/         # Daily session notes
```

## Key Files

| File | Purpose | Edit Rule |
|------|---------|-----------|
| `context.md` | Current state, project, blockers | Rewrite every session |
| `Resources/learned-facts.md` | Cross-session user + stack knowledge | APPEND ONLY |
| `Resources/decisions.md` | Design decisions with rationale | APPEND ONLY |
| `Resources/patterns.md` | Recurring patterns catalog | APPEND ONLY |
| `log.md` | Chronological session log | APPEND ONLY |
| `Areas/workflows.md` | Your maintenance instructions | Write once, never change |

## Global Config (optional)

For persistent personality/skills across all projects, place in your AI tool's global config:
- **OpenCode:** `~/.config/opencode/AGENTS.md` — link SOUL.md for identity, projects for workflows
- **Claude Code:** `~/.claude/CLAUDE.md` — same split
- **Cursor:** Rules files in `.cursor/rules/`
- **Codex:** `AGENTS.md` in repo root or home directory
