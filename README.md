# Ardtire Context Repo

## Status

This repository is the canonical continuity, handoff, and prompt-operating layer for the Ardtire workspace.

It is not the implementation source of truth.
It is not the dedicated docs-site source of truth.

Its job is to preserve durable working context across chats, sessions, and repo transitions.

## Workspace Authority Model

The Ardtire workspace currently contains multiple top-level areas with different responsibilities.

### Canonical implementation authority

- `../ardtire-source/`

This is the canonical home of implementation truth and runnable source code.

### Dedicated docs-repo authority

- `../ardtire-docs/`

This is the dedicated docs-repo / docs-site authority layer.

### Canonical continuity and prompt-operating authority

- `.`

This repository, `ardtire-context`, is the canonical home for:

- continuity state
- handoff material
- durable session context
- workflow memory
- prompt-library authority
- cross-repo verification notes

### Workspace supporting documentation

- `../docs/`

This is workspace-level supporting documentation.

It may explain the operating model, automation model, or workflow decisions, but it is not the canonical continuity authority and it is not the implementation authority.

## What This Repo Is For

This repo exists to preserve the durable context needed to keep work coherent over time, especially when chat context is ephemeral.

It should help answer questions such as:

- What are we working on right now?
- What changed recently?
- What remains blocked or unresolved?
- What decisions have been accepted?
- What is the correct prompt-library structure?
- What should the next session do first?
- What assumptions have actually been verified?

## What This Repo Is Not For

This repo should not become:

- a shadow implementation repo
- a second docs-site repo
- an unbounded scratchpad
- a duplicate authority layer for files that belong in `ardtire-source`
- a duplicate publication layer for files that belong in `ardtire-docs`

## Internal Structure

### `CURRENT/`

Live working state for the current slice of work.

Typical contents include:

- active work
- blockers
- current phase
- priorities
- handoff packet
- next actions
- open questions
- recent changes

### `SYSTEM/`

Durable summaries, indexes, and stable cross-session reference material.

Typical contents include:

- architecture summary
- automation blueprint
- decision log index
- domain summary
- implementation order
- project context
- repo map
- system invariants
- workflow manifest

### `SYNC/`

Cross-repo verification and drift-tracking material.

This area should distinguish between:

- drafted assumptions
- applied local state
- committed state
- pushed state
- actually verified facts

### `SESSIONS/`

Historical session records and dated handoff continuity.

### `TEMPLATES/`

Reusable templates for continuity artifacts.

### `PROMPTS/`

The canonical standardized prompt library.

This directory is the authoritative home of prompt-library structure and prompt-family ownership.

### `BOOTSTRAP_PROMPTS/`

Top-level transitional compatibility material only.

This directory is **not** the canonical home of the prompt library and must not become a second active prompt tree.

## Prompt-Library Authority

The canonical standardized prompt library lives under:

- `PROMPTS/`

Within that library:

- active canonical bootstrap prompts live under `PROMPTS/BOOTSTRAP_PROMPTS/`
- active canonical operating prompts live under `PROMPTS/OPERATING_PROMPTS/`
- active canonical workflow prompts live under `PROMPTS/WORKFLOW_PROMPTS/`
- active canonical task prompts live under `PROMPTS/TASK_PROMPTS/`
- active canonical user shortcut prompts live under `PROMPTS/USER_SHORTCUT_PROMPTS/`
- legacy prompt artifacts live under `PROMPTS/LEGACY_PROMPTS/`

The canonical prompt-library definition files are:

- `PROMPTS/WORKFLOW_STANDARD_PROMPTS_LIBRARY.md`
- `PROMPTS/index.md`

The workspace-level file:

- `../docs/WORKFLOW_STANDARD_PROMPT_LIBRARY.md`

is a supporting explainer only.
It is not the canonical authority for prompt-family structure, numbering, ownership, or legacy policy.

## Operating Rules

### 1. Be explicit about state

Never blur these states together:

- drafted in chat
- applied locally
- committed
- pushed
- verified

### 2. Verify before promoting

Do not treat assumptions as verified repo truth.

### 3. Keep authority boundaries clean

- implementation truth belongs in `../ardtire-source/`
- docs-site truth belongs in `../ardtire-docs/`
- continuity and prompt-library truth belongs here
- workspace support material belongs in `../docs/`

### 4. Avoid duplicate ownership

The same operational rule should not silently have competing authorities in multiple places.

### 5. Keep continuity high-signal

This repo should optimize for clarity, continuity, and session restart usefulness.

## Recommended Reading Order

For someone entering the workspace fresh, the best reading order is:

1. `CURRENT/HANDOFF_PACKET.md`
2. `CURRENT/ACTIVE_WORK.md`
3. `CURRENT/CURRENT_PRIORITIES.md`
4. `SYSTEM/PROJECT_CONTEXT.md`
5. `SYSTEM/REPO_MAP.md`
6. `PROMPTS/WORKFLOW_STANDARD_PROMPTS_LIBRARY.md`
7. `PROMPTS/index.md`

## Summary

`ardtire-context` is the durable continuity layer for the Ardtire workspace.

It is the canonical home of:

- current-state continuity
- session handoff
- workflow memory
- prompt-library authority
- verification and drift-tracking support

It should remain narrow, explicit, and authority-aware.