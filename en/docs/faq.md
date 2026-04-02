# FAQ

## Why not store everything in MEMORY.md?
Because long-term memory should stay curated. If everything goes in there, it becomes noisy and less useful.

## Why keep daily logs?
Daily logs preserve context, make it easier to review what happened, and provide a safe place for temporary information.

## What belongs in L3?
Anything reusable: rules, methods, best practices, troubleshooting steps, and architecture notes.

## Should I duplicate content across layers?
Not fully. Summarize when promoting information upward.

## Is `session-memory` a custom shell script?
No. In OpenClaw, it is an internal hook configured in the main config. Shell scripts can be used as supplements or custom extensions.

## What is the simplest rule to remember?
- L1 records process
- L2 records preferences
- L3 records methods

## Why use `write` instead of `edit` sometimes?
`write` is safer for large rewrites. `edit` is better for small, targeted replacements.
