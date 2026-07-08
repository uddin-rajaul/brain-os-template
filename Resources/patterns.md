---
tags: [resource, patterns]
---

# Recurring Patterns

_Extracted patterns observed across sessions. APPEND ONLY — never rewrite the whole file._

> **Default seed:** Foundational patterns that make this vault system work.

## Source → Wiki → Schema

The three-layer model. RAW/ holds immutable sources. The Wiki (markdown files) is AI-maintained. Schema files (CLAUDE.md, SOUL.md, workflows.md) tell the AI how to maintain the wiki. Changes flow up from sources through the AI to the wiki; schema constrains the AI's maintenance behavior.

## MOC-as-Hub

Map of Content notes are graph hubs, not content containers. They link to atomic notes via [[wiki links]]. Tags filter by type. Every MOC is tagged `moc`. When a topic reaches 5+ notes, create a dedicated MOC.

## Append-Only Immutability

Knowledge files (learned-facts, decisions, patterns, log) are append-only. New information adds at bottom (or top for decisions). Full rewrites destroy accumulated context — the AI cannot retroactively know what was removed. This is non-negotiable.

## Token-Conservative Access

Read as little as needed. context.md is ~100 tokens and sufficient for most sessions. Deeper access is on-demand. This extends session lifespan by not filling context with irrelevant vault content.

## YAGNI Knowledge

Only write knowledge that is genuinely new and non-trivial. If it's obvious, transient, or already well-captured by default patterns, skip the write. Most sessions need 0-1 vault writes.

## Verifier Principle

Complex work gets a maker/checker split. One pass creates/outputs. A second pass verifies correctness before claiming completion. Prevents the AI from conflating "I wrote code" with "the code works." Applied to decisions, patterns, and any non-trivial implementation.

## Loop Engineering: Global → Local

Start with the broadest useful context, then refine. For vault: read context.md (global state) → read specific pages (local detail). Never dive into local context without global orientation first.
