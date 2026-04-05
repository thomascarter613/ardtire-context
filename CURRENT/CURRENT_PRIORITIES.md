---
id: current-current-priorities
title: Current Priorities
doc_type: current_state
status: current
repo_owner: context
canonical: true
generated: false
llm_authored: true
human_approval_required: true
refresh_policy: llm-assisted
last_reviewed: 2026-04-05
staleness_threshold_days: 7
related_files:
  - CURRENT/HANDOFF_PACKET.md
  - CURRENT/ACTIVE_WORK.md
  - CURRENT/NEXT_ACTIONS.md
  - CURRENT/BLOCKERS.md
---

# Current Priorities

## Status

These priorities reflect the current normalization and verification pass for the Ardtire workspace.

They are ordered by dependency and authority risk, not by convenience.

## Priority 1 — Stabilize canonical prompt-library authority

Make the canonical prompt-library files inside `ardtire-context/PROMPTS/` the explicit source of truth.

### Target files

- `../PROMPTS/WORKFLOW_STANDARD_PROMPTS_LIBRARY.md`
- `../PROMPTS/index.md`

### Why this is first

Until these files are normalized, prompt-library ownership remains too easy to misstate elsewhere in the workspace.

### Done condition

Both files clearly state that:

- `PROMPTS/` is the canonical prompt-library root
- active prompt families live under the numbered family directories
- legacy prompt artifacts live under `PROMPTS/LEGACY_PROMPTS/`
- workspace `../../docs/WORKFLOW_STANDARD_PROMPT_LIBRARY.md` is explanatory only
- top-level `../BOOTSTRAP_PROMPTS/` is transitional compatibility only

## Priority 2 — Remove prompt-library authority ambiguity outside the canonical root

Update non-canonical prompt-library explanations so they explicitly defer to `ardtire-context/PROMPTS/`.

### Target files

- `../../docs/WORKFLOW_STANDARD_PROMPT_LIBRARY.md`
- `../BOOTSTRAP_PROMPTS/README.md`

### Why this is second

These are the main places where duplicate or ambiguous prompt ownership could linger after the canonical files are fixed.

### Done condition

Both files clearly defer to the canonical prompt-library files under `../PROMPTS/`.

## Priority 3 — Align workspace tooling to the verified repo structure

Update the helper scripts so they scaffold and maintain the real workspace layout instead of older assumptions.

### Target files

- `../../tooling/scaffold-context-repo.sh`
- `../../tooling/expand-context-prompt-library.sh`

### Why this is third

Once authority is clear on paper, the tooling must stop reintroducing old structure or wrong prompt ownership.

### Done condition

Both scripts:

- target `ardtire-context`
- preserve `PROMPTS/` as canonical
- preserve `PROMPTS/LEGACY_PROMPTS/` as the legacy archive
- treat top-level `BOOTSTRAP_PROMPTS/` as compatibility-only

## Priority 4 — Normalize top-level continuity docs to the same authority model

Bring the main context-repo narrative files into alignment with the now-clarified workspace boundaries.

### Target files

- `../README.md`
- `../SYSTEM/REPO_MAP.md`
- `../AI_RULES.md`
- `../SYSTEM/WORKFLOW_MANIFEST.md`
- `../SYSTEM/AUTOMATION_BLUEPRINT.md`

### Why this is fourth

These files define how the repo explains itself. They should come after canonical prompt ownership and tooling are stabilized.

### Done condition

All of these files consistently state:

- `ardtire-source` = implementation authority
- `ardtire-docs` = dedicated docs-repo authority
- `ardtire-context` = continuity and prompt-operating authority
- `../../docs/` = supporting workspace documentation
- `PROMPTS/` = canonical prompt-library root

## Priority 5 — Refresh current-state continuity from real applied state

Once the canonicalization files are actually applied locally, update the `CURRENT/` layer to reflect reality instead of chat drafts.

### Target files

- `ACTIVE_WORK.md`
- `CURRENT_PRIORITIES.md`
- `HANDOFF_PACKET.md`
- `RECENT_CHANGES.md`
- `NEXT_ACTIONS.md`

### Why this is fifth

The `CURRENT/` layer is only trustworthy if it reflects actual applied state, not intended state.

### Done condition

The current-state files distinguish clearly between:

- drafted in chat
- applied locally
- committed
- pushed
- verified

## Priority 6 — Verify applied contents, not just file existence

Check the actual local bodies of the highest-risk files after applying them.

### First verification targets

- `../PROMPTS/WORKFLOW_STANDARD_PROMPTS_LIBRARY.md`
- `../PROMPTS/index.md`
- `../BOOTSTRAP_PROMPTS/README.md`
- `../../tooling/scaffold-context-repo.sh`
- `../../tooling/expand-context-prompt-library.sh`

### Why this matters

The tree proves structure, not content.

### Done condition

The highest-risk files are content-verified against the intended canonical model.

## Current Operating Rule

Do not describe a drafted file as applied.
Do not describe an applied file as committed unless that happened.
Do not describe a committed file as pushed unless that happened.
Do not describe a file body as verified merely because the file exists in the tree.

## Summary

The current priority order is:

1. stabilize canonical prompt-library authority
2. subordinate non-canonical prompt-library explanations
3. align tooling to the verified workspace shape
4. normalize top-level continuity docs
5. refresh current-state files from real applied state
6. verify actual contents after applying changes