---
tags: [area, workflows]
---

# Wiki Workflows

_Purpose: Instructions for the AI on maintaining the wiki. Token-conservative first, safety always._

## Memory Budget

| File | Read | Write | Token cost |
|------|------|-------|------------|
| `context.md` | Session start | Rewrite (≤50 lines) | ~100 |
| `_MOC.md` | Only if navigating | Rewrite (curated) | ~100 |
| `index.md` | Only if need catalog | Rewrite (curated) | ~150 |
| `log.md` | Never pre-read | Append only | ~0 read |
| `Resources/learned-facts.md` | On demand | Append only | ~0 read |
| `Resources/decisions.md` | On demand | Append only | ~0 read |
| `Resources/patterns.md` | On demand | Append only | ~0 read |
| `Areas/workflows.md` | This file | Never change | ~0 |

## Session Startup (minimal)

1. **Read `context.md` only.** That's the entry point. ~100 tokens.
2. If context references specific pages and they're relevant, read those. Otherwise skip.
3. Do NOT pre-read _MOC.md, index.md, log.md, or resources unless the task needs them.

## Writing Rules (SAFETY CRITICAL)

**NEVER use `write` on these files — always `edit` to append:**

| File | Rule |
|------|------|
| `Resources/learned-facts.md` | Append at bottom |
| `Resources/decisions.md` | Prepend new entry |
| `Resources/patterns.md` | Append new pattern or edit existing description |
| `log.md` | Append at bottom |

**Safe to rewrite (curated indexes):**
- `context.md` — state snapshot, rewritten every session
- `_MOC.md` — hub links, rewritten when structure changes
- `index.md` — page catalog, rewritten when pages change

## When to Skip Memory Operations

Do NOT read from or write to vault if:
- Task is trivial (single edit, quick answer, simple command)
- Task has no lasting knowledge value
- You're mid-session and already have context

## Session Teardown (minimal)

Only if something meaningful happened:
1. Update `context.md` if state changed
2. Append one-liner to `log.md`
3. Skip everything else unless structure changed
