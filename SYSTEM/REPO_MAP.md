# Repo Map

## Status

This document is the system-level map of the Ardtire workspace and the internal authority structure of `ardtire-context`.

It is intended to help humans and LLMs quickly understand where truth belongs and how the top-level workspace areas relate to one another.

## Workspace Map

The workspace currently includes these relevant top-level areas:

- `../ardtire-source/`
- `../ardtire-docs/`
- `../ardtire-context/`
- `../docs/`

## Top-Level Authority Model

### `../ardtire-source/`

Canonical implementation authority.

This is the source-of-truth location for:

- runnable code
- implementation artifacts
- code-level behavior
- engineering changes that belong to the implementation layer

### `../ardtire-docs/`

Dedicated docs-repo / docs-site authority.

This is the source-of-truth location for:

- documentation-site code
- documentation-site content
- published docs presentation concerns
- docs-repo deliverables that belong to the dedicated docs repo

### `../ardtire-context/`

Canonical continuity and prompt-operating authority.

This repo is the source-of-truth location for:

- current-state continuity
- session handoff material
- durable workflow memory
- prompt-library authority
- cross-repo verification notes
- drift-tracking support
- continuity-oriented summaries and indexes

### `../docs/`

Workspace-level supporting documentation.

This area may contain:

- operating-model explanations
- workflow notes
- automation explainers
- supporting reference material

It is useful, but it is not the canonical implementation authority, not the canonical docs-site authority, and not the canonical prompt-library authority.

## Internal Map of `ardtire-context`

### `CURRENT/`

Purpose:
Track the live working state for the current slice of work.

Typical contents:
- active work
- blockers
- current phase
- current priorities
- handoff packet
- next actions
- open questions
- recent changes

### `SYSTEM/`

Purpose:
Store durable summaries, maps, indexes, and stable reference material that should survive across sessions.

Typical contents:
- architecture summary
- integration profile
- automation blueprint
- decision log index
- domain summary
- implementation order
- project context
- repo map
- system invariants
- workflow manifest

### `SYNC/`

Purpose:
Track verification status and drift between assumptions and repo reality.

This area should help distinguish:
- drafted assumptions
- applied local changes
- committed changes
- pushed changes
- actually verified state

### `SESSIONS/`

Purpose:
Store historical session records and dated continuity artifacts.

### `TEMPLATES/`

Purpose:
Provide reusable templates for continuity documents and handoff artifacts.

### `PROMPTS/`

Purpose:
Hold the canonical standardized prompt library.

This is the authoritative prompt-library root.

### `BOOTSTRAP_PROMPTS/`

Purpose:
Top-level transitional compatibility material only.

This directory is not a canonical prompt-library authority root and must not become a second active prompt tree.

## Prompt-Library Map

The canonical standardized prompt library lives under:

- `../PROMPTS/`

Its main active families are:

- `../PROMPTS/BOOTSTRAP_PROMPTS/`
- `../PROMPTS/OPERATING_PROMPTS/`
- `../PROMPTS/WORKFLOW_PROMPTS/`
- `../PROMPTS/TASK_PROMPTS/`
- `../PROMPTS/USER_SHORTCUT_PROMPTS/`

Its legacy archive is:

- `../PROMPTS/LEGACY_PROMPTS/`

The canonical prompt-library definition files are:

- `../PROMPTS/WORKFLOW_STANDARD_PROMPTS_LIBRARY.md`
- `../PROMPTS/index.md`

The workspace-level file:

- `../../docs/WORKFLOW_STANDARD_PROMPT_LIBRARY.md`

is explanatory only and must not be treated as the authority source for prompt-family structure, numbering, ownership, or archive policy.

## Repo Boundary Rules

### Rule 1: keep implementation truth in `ardtire-source`

If a file primarily defines runnable system behavior, it belongs in `../ardtire-source/`, not here.

### Rule 2: keep docs-site truth in `ardtire-docs`

If a file primarily defines the dedicated docs repo or docs site, it belongs in `../ardtire-docs/`, not here.

### Rule 3: keep continuity truth in `ardtire-context`

If a file primarily exists to preserve continuity, handoff, workflow memory, verification state, or prompt-library governance, it belongs here.

### Rule 4: treat workspace `docs/` as supporting material

The workspace-level `../docs/` area may explain the system, but it should not silently compete with the canonical authority layers.

### Rule 5: avoid duplicate ownership

The same operational rule should not have competing authoritative homes in multiple places.

## Reading Guidance

For a new session or a new collaborator, the most useful reading order is:

1. `../CURRENT/HANDOFF_PACKET.md`
2. `../CURRENT/ACTIVE_WORK.md`
3. `../CURRENT/CURRENT_PRIORITIES.md`
4. `PROJECT_CONTEXT.md`
5. this file
6. `../PROMPTS/WORKFLOW_STANDARD_PROMPTS_LIBRARY.md`
7. `../PROMPTS/index.md`

## Summary

The Ardtire workspace is intentionally split into separate top-level authority areas:

- implementation authority in `ardtire-source`
- dedicated docs-repo authority in `ardtire-docs`
- continuity and prompt-operating authority in `ardtire-context`
- supporting cross-workspace explanation in `docs`

Within `ardtire-context`, the canonical prompt library lives under `PROMPTS/`, the legacy prompt archive lives under `PROMPTS/LEGACY_PROMPTS/`, and the top-level `BOOTSTRAP_PROMPTS/` directory is transitional compatibility material only.