# OpenClaw L0-L3 Memory Architecture

A practical four-layer memory setup for OpenClaw.

## What this is

This repo documents a layered memory strategy for OpenClaw so the assistant can:

- keep session context fresh
- retain daily notes without pollution
- preserve stable user preferences
- accumulate reusable knowledge and lessons

## The 4 layers

### L0 — Session Context
- Live conversation state
- Not persisted
- Shortest-lived layer

### L1 — Daily Memory
- `memory/YYYY-MM-DD.md`
- Stores today’s work, temporary context, and in-progress notes
- Acts as the raw log layer

### L2 — Long-term Curated Memory
- `MEMORY.md`
- Stores stable preferences, long-term background, and recurring facts
- Should stay small and curated

### L3 — Knowledge & Lessons
- `knowledge/`
- `learnings/`
- Stores reusable methods, rules, troubleshooting notes, and best practices

## Repository layout

```text
workspace/
├── MEMORY.md
├── memory/
│   └── YYYY-MM-DD.md
├── knowledge/
│   ├── memory-architecture-notes.md
│   ├── memory-upgrade-rules.md
│   └── openclaw-config.md
└── learnings/
    └── openclaw-memory-lessons.md
```

## OpenClaw integration point

The actual memory entry point lives in OpenClaw’s main config:

- `~/.openclaw/openclaw.json`

Relevant setting:

- `hooks.internal.entries.session-memory.enabled = true`
- `hooks.internal.entries.session-memory.config.sources.memory.path = ~/.openclaw/workspace/memory`

That means the `memory/` folder is already recognized as an internal memory source.

## Upgrade rules

### Move from L1 → L2 when:
- the item is a stable preference
- it will be reused often
- it affects future collaboration
- it should survive across sessions

### Move from L1/L2 → L3 when:
- it is a rule or method, not just a fact
- it can be reused in similar tasks
- it explains how to do something, not just what happened

## Examples

### L2 examples
- default search tool preference
- communication style preference
- long-term project background

### L3 examples
- the memory hierarchy itself
- upgrade rules
- tool usage lessons such as `edit` vs `write`

## Practical rule of thumb

- **L1**: record the process
- **L2**: record stable preferences
- **L3**: record reusable methods

## Notes

- Don’t dump everything into `MEMORY.md`
- Keep `L3` as a knowledge base, not a journal
- Prefer `write` for large file rewrites and `edit` for small precise changes

## One-line summary

> L1 records process, L2 records preferences, L3 records methods.

## Files included in this repo

- `README.md` — overview and quick start
- `docs/architecture.md` — layer definitions and structure
- `docs/workflow.md` — how to write to each layer
- `docs/faq.md` — common questions and pitfalls
- `examples/` — sample files and snippets

---

If you want, you can split this into a standard GitHub docs layout.
