---
tags: [resource, decisions]
---

# Design Decisions

_Decision journal with rationale. Prepend new entries. APPEND ONLY — never rewrite the whole file._

> **Default seed:** Foundational vault architecture decisions.

## vault-01: Why append-only for knowledge files

**Date:** 2026-07-08
**Context:** LLM-maintained wiki needs to preserve historical knowledge across sessions.
**Decision:** learned-facts.md, decisions.md, patterns.md, and log.md are append-only. Never use write on these files — only edit to add content.
**Rationale:** An AI that rewrites knowledge files can accidentally delete information it doesn't know it should keep. Append-only guarantees no data loss. The overhead of occasional duplication is far less than the risk of silent deletion.
**Tradeoffs:** Files grow over time. Periodically archive old entries (move to Archives/) to keep files manageable.

## vault-02: Why SOUL.md + AGENTS.md split

**Date:** 2026-07-08
**Context:** Need to separate identity/permanence from project workflows.
**Decision:** SOUL.md holds identity, tone, refusal rules (81 lines). AGENTS.md holds project instructions, vault rules, workflows (90 lines).
**Rationale:** Identity rarely changes. Workflows evolve with the project. Splitting means you can update project instructions without touching personality, and vice versa. Also keeps file sizes small enough to read entirely.
**Tradeoffs:** One extra file to manage. Two reads instead of one on full initialization.

## vault-03: Why PARA folders + MOC links instead of pure PARA or pure Zettelkasten

**Date:** 2026-07-08
**Context:** Need organization that scales with LLM context limits.
**Decision:** Use PARA folders (Projects/Areas/Resources/Archives) for broad category sorting. Use MOC hub notes with [[wiki links]] for cross-connections.
**Rationale:** Pure PARA is hierarchical and misses cross-domain connections. Pure Zettelkasten (flat folder, all links) becomes hard to navigate without a human brain. PARA gives the AI a quick file-system filter. MOC links give graph connectivity. Both together cost nothing and cover each other's weaknesses.
**Tradeoffs:** More structure to remember. But the structure is documented in workflows.md and the AI follows instructions, so it costs the human nothing.

## vault-04: Why token-conservative read pattern

**Date:** 2026-07-08
**Context:** LLM context windows fill quickly. Pre-reading the whole vault wastes tokens.
**Decision:** Only pre-read context.md (~100t) at session start. Read other pages on demand. Do NOT pre-read _MOC.md, index.md, log.md, or resource files unless the task needs them.
**Rationale:** Most sessions only need current state (context.md). Pre-reading the full vault is wasteful — by session 10, it would consume significant context without being useful. On-demand access keeps context lean and sessions productive.
**Tradeoffs:** Slightly slower if a task suddenly needs background. But context.md should link to relevant pages, making the lookup fast.

## vault-05: Why YAGNI for knowledge writing

**Date:** 2026-07-08
**Context:** Without discipline, the AI writes everything to the vault, bloating it with noise.
**Decision:** Only write knowledge that is genuinely new and non-trivial. Skip writes for obvious, transient, or well-covered information. 0-1 vault writes per session is the target.
**Rationale:** Vault bloat reduces signal-to-noise ratio and wastes write operations. The vault is a curated knowledge base, not a transcript. If the AI can reconstruct the information from its training data, it probably doesn't need to be in the vault.
**Tradeoffs:** Some genuinely useful facts might be skipped. But the cost of omission is lower than the cost of noise — omitted facts can be added later; noise is hard to clean up.
