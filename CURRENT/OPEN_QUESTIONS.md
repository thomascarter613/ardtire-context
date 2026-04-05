---
id: current-open-questions
title: Open Questions
doc_type: current_state
status: current
repo_owner: context
canonical: true
generated: false
llm_authored: true
human_approval_required: true
refresh_policy: llm-assisted
last_reviewed: 2026-04-05
staleness_threshold_days: 10
related_files:
  - CURRENT/HANDOFF_PACKET.md
  - CURRENT/NEXT_ACTIONS.md
  - CURRENT/BLOCKERS.md
---

# Open Questions

## Status

These are the currently open questions that still matter to the normalization and verification pass.

They should remain limited to questions that materially affect execution, ownership, or verification.

## OQ-01 — Which drafted files have actually been applied locally?

### Why this matters

A large set of normalization files has been drafted in chat, but file existence in the tree does not prove those drafted contents were applied.

### What remains unknown

Whether the current local bodies of the following files already match the drafted normalized versions:

- `../PROMPTS/WORKFLOW_STANDARD_PROMPTS_LIBRARY.md`
- `../PROMPTS/index.md`
- `../../docs/WORKFLOW_STANDARD_PROMPT_LIBRARY.md`
- `../BOOTSTRAP_PROMPTS/README.md`
- `../../tooling/scaffold-context-repo.sh`
- `../../tooling/expand-context-prompt-library.sh`
- `../README.md`
- `../SYSTEM/REPO_MAP.md`
- `../AI_RULES.md`
- `../SYSTEM/WORKFLOW_MANIFEST.md`
- `../SYSTEM/AUTOMATION_BLUEPRINT.md`

### Resolution path

Inspect the actual local file contents and update continuity files from verified state.

---

## OQ-02 — Should top-level `BOOTSTRAP_PROMPTS/` remain permanently or eventually be removed?

### Why this matters

The workspace currently has both:

- `../BOOTSTRAP_PROMPTS/`
- `../PROMPTS/BOOTSTRAP_PROMPTS/`

and the intended model treats the top-level directory as compatibility-only.

### Current best interpretation

Top-level `BOOTSTRAP_PROMPTS/` should remain transitional only and ideally become README-only or removable later.

### What remains unknown

Whether you want to keep it indefinitely as a compatibility marker or remove it after migration is complete.

---

## OQ-03 — Are any other files in workspace `docs/` supposed to be canonical rather than supporting-only?

### Why this matters

The current normalization model treats workspace-level `../../docs/` as supporting explanation, not as the canonical authority for implementation, continuity, or prompt-library governance.

### What remains unknown

Whether any specific files in `../../docs/` are intentionally meant to be canonical for a particular subject area.

### Current default assumption

Unless explicitly stated otherwise, `../../docs/` should be treated as supporting workspace documentation.

---

## OQ-04 — Is `ardtire-docs` already the intended long-term docs authority, or is it still transitional?

### Why this matters

The normalization model currently treats:

- `../../ardtire-docs/`

as the dedicated docs-repo / docs-site authority.

### What remains unknown

Whether that repo is already fully intended as the long-term documentation authority or still in transition.

### Current default assumption

Treat `ardtire-docs` as the dedicated docs authority unless a future decision explicitly changes that.

---

## OQ-05 — What should be the final policy for legacy prompt artifacts?

### Why this matters

The local structure already shows:

- `../PROMPTS/LEGACY_PROMPTS/`

which is the correct long-term archive location.

### What remains unknown

Whether the policy should be:

- archive-only with no new additions except true retirements,
- archive plus compatibility notes,
- or archive plus preserved historical variants beyond the currently visible legacy files.

### Current default assumption

Use `PROMPTS/LEGACY_PROMPTS/` only for retired, superseded, unnumbered, or migration-era prompt artifacts.

---

## OQ-06 — In what order should verification happen after local application?

### Why this matters

The tree confirms structure, not file bodies.
If verification order is sloppy, continuity files can drift again.

### Current recommended order

1. `../PROMPTS/WORKFLOW_STANDARD_PROMPTS_LIBRARY.md`
2. `../PROMPTS/index.md`
3. `../BOOTSTRAP_PROMPTS/README.md`
4. `../../tooling/scaffold-context-repo.sh`
5. `../../tooling/expand-context-prompt-library.sh`

### What remains open

Whether you want to preserve this order or use a different verification order after local application.

---

## OQ-07 — Which of the current continuity files should be refreshed immediately after applying changes?

### Why this matters

Once canonicalization drafts are actually applied locally, the `CURRENT/` layer should reflect reality rather than intention.

### Likely refresh set

- `ACTIVE_WORK.md`
- `CURRENT_PRIORITIES.md`
- `NEXT_ACTIONS.md`
- `HANDOFF_PACKET.md`
- `RECENT_CHANGES.md`
- this file

### What remains open

Whether all of these should be refreshed immediately or only the highest-signal subset first.

## Working Rule

If an open question does not materially affect current execution, it should not stay in this file.

This file should track only unresolved questions that change:
- what we do next,
- where authority belongs,
- how verification is performed,
- or how migration is completed.

## Summary

The main unresolved issue is not workspace structure anymore.

The main unresolved issue is content verification and finalization of a few remaining policy choices around:
- top-level `BOOTSTRAP_PROMPTS/`
- workspace `docs/` authority boundaries
- verification order
- and post-apply continuity refresh timing