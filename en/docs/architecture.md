# Architecture

## Overview

OpenClaw’s memory design is split into four layers so each kind of information has a clear home.

## Layer map

### L0 — Session Context
- In-memory only
- Used for the current conversation
- Cleared naturally as context shifts

### L1 — Daily Memory
- `memory/YYYY-MM-DD.md`
- Raw daily notes and running context
- Short-lived and easy to append

### L2 — Curated Memory
- `MEMORY.md`
- Stable, long-term preferences and background
- Should be concise and carefully selected

### L3 — Knowledge & Lessons
- `knowledge/`
- `learnings/`
- Reusable rules, methods, and best practices

## Why this structure works

- Keeps transient data out of long-term memory
- Prevents `MEMORY.md` from becoming noisy
- Makes reusable knowledge explicit and searchable
- Helps the assistant behave consistently across sessions

## Integration point

OpenClaw already exposes an internal `session-memory` hook in its main config:

- `hooks.internal.entries.session-memory.enabled = true`
- `hooks.internal.entries.session-memory.config.sources.memory.path = ~/.openclaw/workspace/memory`

That means the `memory/` directory is the core daily memory source.

## Recommended rule

- Put the process in **L1**
- Put stable preferences in **L2**
- Put methods and rules in **L3**
