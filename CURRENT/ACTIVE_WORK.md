---
id: current-active-work
title: Active Work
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
  - CURRENT/CURRENT_PRIORITIES.md
  - CURRENT/NEXT_ACTIONS.md
  - CURRENT/BLOCKERS.md
---

# Active Work

## Active Workstream

Normalize and verify the `ardtire-context` repository against the now-verified Ardtire workspace structure.

## Current Objective

Bring the actual local file contents into alignment with the clarified workspace authority model and canonical prompt-library model.

## Verified Structural Baseline

The workspace currently includes these relevant top-level areas:

- `../ardtire-source/`
- `../ardtire-docs/`
- `../ardtire-context/`
- `../docs/`
- `../tooling/`

Within `ardtire-context`, the following key structural facts are verified:

- `PROMPTS/` exists as the canonical prompt-library root
- `PROMPTS/BOOTSTRAP_PROMPTS/` exists
- `PROMPTS/LEGACY_PROMPTS/` exists
- top-level `BOOTSTRAP_PROMPTS/` also exists
- `CURRENT/`, `SYSTEM/`, `SYNC/`, `SESSIONS/`, and `TEMPLATES/` exist

## Canonicalization Goal

Ensure the actual local contents reflect this model:

- `ardtire-source` = canonical implementation authority
- `ardtire-docs` = dedicated docs-repo authority
- `ardtire-context` = continuity and prompt-operating authority
- `docs/` = supporting workspace explanation
- `PROMPTS/` = canonical prompt-library root
- `PROMPTS/LEGACY_PROMPTS/` = legacy prompt archive
- top-level `BOOTSTRAP_PROMPTS/` = transitional compatibility only

## Immediate Tasks

1. Apply the drafted canonicalization files locally in the correct order.
2. Verify the actual file contents after applying them.
3. Update continuity files to reflect real applied state.
4. Avoid describing drafted chat output as already applied.

## Priority Apply Order

1. `PROMPTS/WORKFLOW_STANDARD_PROMPTS_LIBRARY.md`
2. `PROMPTS/index.md`
3. `../docs/WORKFLOW_STANDARD_PROMPT_LIBRARY.md`
4. `BOOTSTRAP_PROMPTS/README.md`
5. `../tooling/scaffold-context-repo.sh`
6. `../tooling/expand-context-prompt-library.sh`
7. `README.md`
8. `SYSTEM/REPO_MAP.md`
9. `AI_RULES.md`
10. `SYSTEM/WORKFLOW_MANIFEST.md`
11. `SYSTEM/AUTOMATION_BLUEPRINT.md`
12. refresh `CURRENT/` files from actual applied state

## Success Condition

This workstream is complete when:

- the key context-repo files all reflect the same authority model
- the canonical prompt-library ownership model is explicit everywhere it needs to be
- workspace `docs/` is clearly subordinate for prompt-library explanation
- top-level `BOOTSTRAP_PROMPTS/` is clearly transitional only
- continuity files reflect actual applied local state rather than chat-only drafts

## Current Constraint

The main remaining uncertainty is content verification.

The tree verifies structure and file presence, but not the internal contents of every file.