---
id: current-next-actions
title: Next Actions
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
  - CURRENT/CURRENT_PRIORITIES.md
  - CURRENT/ACTIVE_WORK.md
  - CURRENT/BLOCKERS.md
  - CURRENT/OPEN_QUESTIONS.md
---

# Next Actions

## Status

These are the immediate next actions for the current normalization and verification pass.

They are intentionally concrete and ordered.

## Action 1 — Apply canonical prompt-library definition updates

Apply the normalized contents for:

- `../PROMPTS/WORKFLOW_STANDARD_PROMPTS_LIBRARY.md`
- `../PROMPTS/index.md`

### Why first

These files define prompt-library authority.
Other related files should defer to them.

### Success check

Both files clearly state that:

- `PROMPTS/` is the canonical prompt-library root
- `PROMPTS/LEGACY_PROMPTS/` is the legacy archive
- `../../docs/WORKFLOW_STANDARD_PROMPT_LIBRARY.md` is explanatory only
- top-level `../BOOTSTRAP_PROMPTS/` is transitional compatibility only

## Action 2 — Apply non-canonical prompt-library clarification files

Apply the normalization drafts for:

- `../../docs/WORKFLOW_STANDARD_PROMPT_LIBRARY.md`
- `../BOOTSTRAP_PROMPTS/README.md`

### Why second

These files remove ambiguity outside the canonical prompt-library root.

### Success check

Both files clearly defer to `../PROMPTS/`.

## Action 3 — Apply tooling corrections

Apply the normalized contents for:

- `../../tooling/scaffold-context-repo.sh`
- `../../tooling/expand-context-prompt-library.sh`

### Why third

Once prompt-library ownership is clear, the helper scripts must stop reintroducing older structure assumptions.

### Success check

Both scripts:

- target `ardtire-context`
- preserve `PROMPTS/` as canonical
- preserve `PROMPTS/LEGACY_PROMPTS/` as the legacy archive
- treat top-level `BOOTSTRAP_PROMPTS/` as compatibility-only

## Action 4 — Apply top-level context repo normalization files

Apply the normalized contents for:

- `../README.md`
- `../SYSTEM/REPO_MAP.md`
- `../AI_RULES.md`
- `../SYSTEM/WORKFLOW_MANIFEST.md`
- `../SYSTEM/AUTOMATION_BLUEPRINT.md`

### Why fourth

These files should reflect the already-stabilized authority model after canonical prompt ownership and tooling are corrected.

### Success check

All of these files consistently describe:

- `ardtire-source` as implementation authority
- `ardtire-docs` as dedicated docs-repo authority
- `ardtire-context` as continuity and prompt-operating authority
- `../../docs/` as supporting workspace documentation

## Action 5 — Refresh current-state continuity files from real applied state

After the above files are actually applied locally, refresh:

- `ACTIVE_WORK.md`
- `CURRENT_PRIORITIES.md`
- `HANDOFF_PACKET.md`
- `RECENT_CHANGES.md`
- this file

### Why fifth

The `CURRENT/` layer should describe what is real, not what was merely proposed in chat.

### Success check

Each current-state file distinguishes clearly between drafted, applied, committed, pushed, and verified.

## Action 6 — Verify contents of the highest-risk files

Verify the actual local bodies of:

- `../PROMPTS/WORKFLOW_STANDARD_PROMPTS_LIBRARY.md`
- `../PROMPTS/index.md`
- `../BOOTSTRAP_PROMPTS/README.md`
- `../../tooling/scaffold-context-repo.sh`
- `../../tooling/expand-context-prompt-library.sh`

### Why sixth

The tree confirms existence and structure, but not the file bodies.

### Success check

The highest-risk files are confirmed to match the intended normalized content.

## Action 7 — Update recent-changes logging from verified reality

Once actual application and verification occur, update:

- `RECENT_CHANGES.md`

### Why seventh

Recent-changes logging should reflect real applied and verified state, not draft-only intentions.

### Success check

Recent changes are logged with explicit state labels.

## Current Rule

Until a file is actually changed locally, treat the repo-ready content from chat as drafted only.

Until a changed local file is inspected, do not treat its contents as verified.

Until a local commit exists, do not say committed.

Until a remote push exists, do not say pushed.