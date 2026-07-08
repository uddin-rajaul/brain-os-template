---
tags: [resource, facts]
---

# Learned Facts

_Cross-session knowledge the AI has learned about the user, stack, and setup. APPEND ONLY — never rewrite the whole file._

> **Default seed:** These entries teach the AI how the vault itself works. The human adds their own facts as sessions unfold.

## Vault Model

- This vault is an LLM Wiki: the AI writes it, the human reads it. Opposite of RAG — knowledge is compiled once, kept current, not re-derived on every query.
- The AI owns wiki maintenance. The human curates sources and asks good questions.
- Three layers: RAW/ (immutable sources) → Wiki (AI-managed markdown) → Schema (CLAUDE.md, SOUL.md, workflows.md tell AI how to maintain).

## Structure

- PARA folders (Projects/Areas/Resources/Archives) for high-level org
- MOC (Map of Content) notes as graph hubs with `moc` tag
- [[wiki links]] for cross-references between notes
- Frontmatter tags for filtering (moc, area, resource, session, active, project)
- context.md is the session entry point (~100 tokens, rewritten each session)

## Safety Rules

- Resources/learned-facts.md, decisions.md, patterns.md, log.md — APPEND ONLY, never write/rewrite
- Areas/workflows.md — write once at creation, never touch after
- These files represent accumulated knowledge. One overwrite destroys session history.

## Session Flow

- Start: read context.md only. Skip _MOC, index, log, resources unless task needs them.
- During: 0-1 writes per session typical. Only write genuinely new, non-trivial knowledge.
- End: update context.md if state changed. One-liner to log.md if anything meaningful. Skip rest unless structure changed.

## Token Discipline

- Pre-read only what's needed. context.md is ~100 tokens.
- Don't pre-read resources — access on demand when relevant.
- Don't read workflows.md — it's this file's instructions to the AI, not reference material for the AI to query.

## Cross-Platform

- CLAUDE.md is the cross-platform standard (Claude Code, OpenCode, Cursor)
- AGENTS.md exists for OpenCode/Codex compatibility with same content
- SOUL.md holds identity/tone — separate from project workflows in CLAUDE.md
