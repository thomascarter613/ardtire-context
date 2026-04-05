---
id: current-blockers
title: Blockers
doc_type: current_state
status: current
repo_owner: context
canonical: true
generated: false
llm_authored: true
human_approval_required: true
refresh_policy: llm-assisted
last_reviewed: 2026-04-05
staleness_threshold_days: 5
related_files:
  - CURRENT/HANDOFF_PACKET.md
  - CURRENT/ACTIVE_WORK.md
  - CURRENT/NEXT_ACTIONS.md
  - CURRENT/OPEN_QUESTIONS.md
---

# Blockers

## Status

These are the current blockers affecting the normalization and verification pass.

A blocker should appear here only if it materially prevents clean progress.

## B-01 — Actual file contents are not yet verified

### Type

Verification blocker

### Description

The workspace tree confirms file and directory existence, but it does not confirm the internal contents of the files we have been normalizing.

This means the canonicalization drafts produced in chat cannot yet be treated as applied truth.

### Affected Areas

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

### Why It Blocks Progress

Until these file bodies are checked or applied, the continuity layer cannot truthfully say the normalized content is real local state.

### Resolution

Inspect or apply the target files locally, then verify their contents explicitly.

---

## B-02 — Canonicalization drafts are not yet confirmed as applied

### Type

Application blocker

### Description

A full set of repo-ready replacement drafts now exists in chat, but there is no verified evidence yet that they have been written into the local files.

### Why It Blocks Progress

Without application confirmation, continuity files risk describing intended state rather than actual state.

### Resolution

Apply the drafted files locally in dependency order, then refresh `CURRENT/` files from real applied state.

---

## B-03 — Top-level `BOOTSTRAP_PROMPTS/` still coexists with the canonical bootstrap family

### Type

Structure / migration blocker

### Description

The workspace currently contains both:

- `../BOOTSTRAP_PROMPTS/`
- `../PROMPTS/BOOTSTRAP_PROMPTS/`

The intended model is that the top-level directory is compatibility-only, but that policy is not yet verified as enforced in the actual file contents.

### Why It Blocks Progress

As long as the top-level directory is not clearly downgraded, prompt ownership can still be misunderstood.

### Resolution

Apply and verify `../BOOTSTRAP_PROMPTS/README.md` so the directory is explicitly transitional only.

---

## B-04 — Workspace-level prompt-library explainer still risks competing with the canonical library definition

### Type

Authority blocker

### Description

The workspace contains both:

- `../PROMPTS/WORKFLOW_STANDARD_PROMPTS_LIBRARY.md`
- `../../docs/WORKFLOW_STANDARD_PROMPT_LIBRARY.md`

The normalized model says the `docs/` version is explanatory only, but that is not yet verified in the actual file content.

### Why It Blocks Progress

Until this is made explicit, prompt-library authority can drift between the canonical context repo and the workspace support docs.

### Resolution

Apply and verify the canonical prompt-library files first, then subordinate the workspace `docs/` explainer.

---

## B-05 — Tooling may still encode older assumptions

### Type

Tooling blocker

### Description

The helper scripts exist locally, but their current contents are not yet verified.

That means they may still assume older pathing or legacy prompt ownership rules.

### Affected Files

- `../../tooling/scaffold-context-repo.sh`
- `../../tooling/expand-context-prompt-library.sh`

### Why It Blocks Progress

If tooling still reflects older assumptions, it can reintroduce drift even after documentation is normalized.

### Resolution

Apply and verify the tooling drafts after the canonical prompt-library files are stabilized.

## Not Currently Considered Blockers

The following are not blockers anymore because the workspace tree has already clarified them structurally:

- the repo-root naming model
- existence of `ardtire-context`
- existence of `ardtire-source`
- existence of `ardtire-docs`
- existence of workspace-level `docs/`
- existence of workspace-level `tooling/`
- existence of `PROMPTS/LEGACY_PROMPTS/`

These are structurally verified from the tree. :contentReference[oaicite:1]{index=1}

## Immediate Unblocking Order

1. verify or apply canonical prompt-library files
2. verify or apply top-level bootstrap compatibility README
3. verify or apply tooling scripts
4. refresh continuity files from actual applied state

## Summary

The main blocker is no longer uncertainty about the workspace structure.

The main blocker is the gap between:
- the normalized file contents drafted in chat,
- and the actual local file contents that still need to be applied or verified.