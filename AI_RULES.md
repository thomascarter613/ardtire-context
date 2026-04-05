# AI Rules

## Status

These rules govern AI-assisted work performed against the Ardtire workspace, especially when using `ardtire-context` as the durable continuity layer.

These rules are intended to reduce drift, preserve authority boundaries, and prevent chat-generated material from being mistaken for verified repo truth.

## Core Principle

AI assistance must preserve the difference between:

- what is being proposed,
- what exists locally,
- what is committed,
- what is pushed,
- and what has actually been verified.

No response should blur those states together.

## Workspace Authority Rules

### `../ardtire-source/`

Treat `ardtire-source` as the canonical implementation authority.

If a file primarily defines runnable behavior, implementation truth, or code-level system behavior, it belongs there.

### `../ardtire-docs/`

Treat `ardtire-docs` as the dedicated docs-repo / docs-site authority.

If a file primarily defines docs-site behavior, docs-site content, or dedicated documentation-repo concerns, it belongs there.

### `.`

Treat `ardtire-context` as the canonical continuity, handoff, and prompt-operating authority.

If a file primarily exists to preserve continuity, workflow memory, session handoff, verification status, or prompt-library governance, it belongs here.

### `../docs/`

Treat the workspace-level `docs/` directory as supporting documentation.

It may explain the operating model, workflow decisions, or automation concepts, but it is not the canonical authority for implementation, continuity, or prompt-library ownership.

## Prompt-Library Rules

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

is explanatory only.
It must not be treated as the authority source for prompt-family structure, numbering, ownership, or legacy policy.

The top-level directory:

- `BOOTSTRAP_PROMPTS/`

is transitional compatibility material only.
It must not become a second active prompt-library tree.

## State-Labeling Rules

AI-assisted work must clearly distinguish these states:

### Drafted in chat

Content proposed in conversation but not yet applied to local files.

### Applied locally

Content written into local files in the working tree, but not yet committed.

### Committed

Content recorded in a local git commit, but not necessarily pushed.

### Pushed

Content pushed to a remote repository.

### Verified

Content or state that has actually been checked against the real repo or file system, rather than assumed.

## Required Response Discipline

When assisting with repo work:

- do not imply a drafted file already exists locally
- do not imply a local change is committed unless that has been verified
- do not imply a committed change is pushed unless that has been verified
- do not imply a file’s internal contents are known merely because the file exists in a tree snapshot
- do not treat older chat output as automatically applied

## Verification Rules

Before promoting a statement as repo truth:

1. verify the relevant file or structure if possible
2. cite the verified evidence when appropriate
3. state clearly when something is only inferred or user-reported
4. prefer “not verified yet” over false certainty

## Drift-Reduction Rules

To reduce drift between chat and repo reality:

- update canonical files before updating supporting explanations
- avoid duplicate authority for the same rule in multiple locations
- keep workspace explanations subordinate to canonical repo-local definitions
- preserve legacy prompt artifacts in `PROMPTS/LEGACY_PROMPTS/`
- keep top-level `BOOTSTRAP_PROMPTS/` minimal and transitional

## File-Generation Rules

When drafting repo-ready files:

- generate complete files, not partial fragments, unless a diff is explicitly requested
- keep filenames explicit and stable
- preserve numbering conventions in the prompt library
- preserve authority boundaries between repos
- prefer boring, durable structure over clever structure

## Session and Handoff Rules

When closing or resuming work:

- update continuity artifacts in a way that makes the next session start cleanly
- prioritize `CURRENT/HANDOFF_PACKET.md`, `CURRENT/ACTIVE_WORK.md`, `CURRENT/CURRENT_PRIORITIES.md`, and `CURRENT/RECENT_CHANGES.md`
- ensure handoff material distinguishes verified fact from proposed next step
- avoid stuffing temporary reasoning into durable canonical files without purpose

## Conflict-Resolution Rule

If two documents appear to define the same rule differently:

1. prefer the canonical authority location for that rule
2. treat supporting workspace docs as subordinate
3. reconcile the duplicate as soon as practical
4. do not silently continue with competing definitions

## Summary

For AI-assisted work in the Ardtire workspace:

- implementation truth belongs in `ardtire-source`
- dedicated docs-site truth belongs in `ardtire-docs`
- continuity and prompt-library truth belongs in `ardtire-context`
- workspace-level `docs/` explains but does not govern
- canonical prompt-library ownership lives under `PROMPTS/`
- legacy prompt artifacts belong in `PROMPTS/LEGACY_PROMPTS/`
- top-level `BOOTSTRAP_PROMPTS/` is transitional only
- drafted, applied, committed, pushed, and verified must never be conflated