---
id: current-handoff-packet
title: Handoff Packet
doc_type: handoff
status: current
repo_owner: context
canonical: true
generated: false
llm_authored: true
human_approval_required: true
refresh_policy: session-close
last_reviewed: 2026-04-05
staleness_threshold_days: 3
related_files:
  - CURRENT/CURRENT_PRIORITIES.md
  - CURRENT/ACTIVE_WORK.md
  - CURRENT/NEXT_ACTIONS.md
  - CURRENT/BLOCKERS.md
  - CURRENT/OPEN_QUESTIONS.md
---

# Handoff Packet

## Status

This file is the primary restart packet for the next chat or working session.

It should let a new session resume useful work quickly without reconstructing the entire prior conversation.

## Current Workspace Shape

The workspace currently includes these relevant top-level areas:

- `../ardtire-source/`
- `../ardtire-docs/`
- `../ardtire-context/`
- `../docs/`
- `../tooling/`

## Canonical Authority Model

### Implementation authority

- `../ardtire-source/`

This is the canonical home of implementation truth and runnable source code.

### Dedicated docs-repo authority

- `../ardtire-docs/`

This is the canonical home of the dedicated docs repo / docs-site layer.

### Continuity and prompt-operating authority

- `.`

This repository, `ardtire-context`, is the canonical home of:

- current-state continuity
- session handoff
- durable workflow memory
- verification notes
- drift tracking
- prompt-library authority

### Workspace supporting documentation

- `../docs/`

This is workspace-level supporting documentation.

It may explain the operating model, workflow model, or automation model, but it is not the canonical authority for implementation truth, continuity truth, or prompt-library governance.

## Canonical Prompt-Library Model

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

The separate top-level directory:

- `BOOTSTRAP_PROMPTS/`

is transitional compatibility material only.
It is not the canonical home of the prompt library.

## Verified Local Facts

The following are verified from the current workspace tree:

- `ardtire-context` exists and contains `CURRENT/`, `SYSTEM/`, `SYNC/`, `SESSIONS/`, `TEMPLATES/`, `PROMPTS/`, and top-level `BOOTSTRAP_PROMPTS/`
- `PROMPTS/LEGACY_PROMPTS/` exists
- `PROMPTS/BOOTSTRAP_PROMPTS/` exists
- `PROMPTS/index.md` exists
- `PROMPTS/WORKFLOW_STANDARD_PROMPTS_LIBRARY.md` exists
- `SYSTEM/REPO_MAP.md` exists
- `SYSTEM/WORKFLOW_MANIFEST.md` exists
- `SYSTEM/AUTOMATION_BLUEPRINT.md` exists
- `AI_RULES.md` exists
- `README.md` exists
- `tooling/scaffold-context-repo.sh` exists
- `tooling/expand-context-prompt-library.sh` exists
- sibling `ardtire-source/` exists
- sibling `ardtire-docs/` exists
- workspace-level `docs/` exists

## Important Constraint

The tree verifies existence and structure.

It does **not** by itself verify the internal contents of every file listed above.

So a future session must keep distinguishing between:

- file existence verified
- file contents verified
- file contents only drafted in chat
- file contents applied locally
- file contents committed
- file contents pushed

## What Has Been Drafted In Chat In This Migration Sequence

The following replacement or normalization drafts have been produced in chat during this sequence, but are not yet verified as applied unless separately confirmed:

- `ardtire-context/BOOTSTRAP_PROMPTS/README.md`
- `tooling/scaffold-context-repo.sh`
- `tooling/expand-context-prompt-library.sh`
- `docs/WORKFLOW_STANDARD_PROMPT_LIBRARY.md`
- `ardtire-context/PROMPTS/index.md`
- `ardtire-context/PROMPTS/WORKFLOW_STANDARD_PROMPTS_LIBRARY.md`
- `ardtire-context/README.md`
- `ardtire-context/SYSTEM/REPO_MAP.md`
- `ardtire-context/AI_RULES.md`
- `ardtire-context/SYSTEM/WORKFLOW_MANIFEST.md`
- `ardtire-context/SYSTEM/AUTOMATION_BLUEPRINT.md`
- this file

These drafts are intended to normalize the workspace around the verified repo structure and authority model.

## Current Migration Goal

Normalize the context repo and supporting workspace documents so they all agree on:

- workspace repo boundaries
- canonical implementation authority
- canonical docs-repo authority
- canonical continuity authority
- canonical prompt-library ownership
- legacy prompt archive placement
- transitional status of top-level `BOOTSTRAP_PROMPTS/`
- explicit distinction between drafted, applied, committed, pushed, and verified state

## Recommended Immediate Next Actions

1. Apply the drafted canonicalization files locally in the order that reduces authority ambiguity first.
2. Verify file contents after applying them, not just file existence.
3. Update continuity files to reflect what was actually applied locally.
4. Only afterward treat any of those changes as committed or pushed if that truly happens.

## Recommended Apply Order

A sensible next apply order is:

1. `ardtire-context/PROMPTS/WORKFLOW_STANDARD_PROMPTS_LIBRARY.md`
2. `ardtire-context/PROMPTS/index.md`
3. `docs/WORKFLOW_STANDARD_PROMPT_LIBRARY.md`
4. `ardtire-context/BOOTSTRAP_PROMPTS/README.md`
5. `tooling/scaffold-context-repo.sh`
6. `tooling/expand-context-prompt-library.sh`
7. `ardtire-context/README.md`
8. `ardtire-context/SYSTEM/REPO_MAP.md`
9. `ardtire-context/AI_RULES.md`
10. `ardtire-context/SYSTEM/WORKFLOW_MANIFEST.md`
11. `ardtire-context/SYSTEM/AUTOMATION_BLUEPRINT.md`
12. refresh current-state files as needed

This order stabilizes canonical ownership first, then tooling, then broader continuity docs.

## Open Questions

The following points may still need explicit confirmation in a future session:

- whether the drafted file bodies were actually applied locally
- whether top-level `BOOTSTRAP_PROMPTS/` should remain as README-only compatibility material or eventually be removed
- whether any workspace-level `docs/` files besides `WORKFLOW_STANDARD_PROMPT_LIBRARY.md` should be explicitly marked as supporting-only
- whether `ardtire-docs` is already the intended long-term docs-site authority or still transitional

## Restart Instruction For The Next Session

When resuming, start by verifying actual local file contents for the highest-priority normalized files rather than assuming the chat drafts were applied.

Prioritize verifying:

1. `PROMPTS/WORKFLOW_STANDARD_PROMPTS_LIBRARY.md`
2. `PROMPTS/index.md`
3. `BOOTSTRAP_PROMPTS/README.md`
4. `tooling/scaffold-context-repo.sh`
5. `tooling/expand-context-prompt-library.sh`

Then update continuity records to reflect the real applied state.

## Summary

The workspace structure is now clear at the directory level:

- `ardtire-source` = implementation truth
- `ardtire-docs` = dedicated docs-repo truth
- `ardtire-context` = continuity and prompt-library truth
- `docs/` = supporting workspace explanation
- `PROMPTS/` = canonical prompt-library root
- `PROMPTS/LEGACY_PROMPTS/` = legacy prompt archive
- top-level `BOOTSTRAP_PROMPTS/` = transitional compatibility only

The remaining work is mainly content normalization and verification of actual local file bodies.