---
id: sync-last-verified-areas
title: Last Verified Areas
doc_type: sync_report
status: current
repo_owner: context
canonical: false
generated: true
generation_method: semi-deterministic
human_approval_required: false
last_reviewed: 2026-04-05
source_inputs:
  - source repo impact summaries
  - docs repo impact summaries
  - context repo verification state
related_files:
  - SYNC/SOURCE_SYNC_STATUS.md
  - SYNC/DOCS_SYNC_STATUS.md
  - CURRENT/RECENT_CHANGES.md
---

# Last Verified Areas

## Purpose

Track what parts of the Ardtire workspace have actually been verified recently, what kind of verification was performed, and what remains unverified.

This file exists to reduce drift between continuity assumptions and real workspace state.

## Verification Rule

Verification must be explicit.

Do not treat:
- chat drafts as verified,
- file existence as proof of file-body correctness,
- local changes as committed unless confirmed,
- committed changes as pushed unless confirmed.

## Latest Verification Snapshot

### Snapshot Date

2026-04-05

### Verification Basis

Workspace tree inspection.

### What This Verification Type Can Confirm

- directory presence
- file presence
- high-level workspace topology
- visible naming and placement of files/directories

### What This Verification Type Cannot Confirm

- actual file bodies
- whether drafted chat replacements were applied
- whether applied local changes were committed
- whether commits were pushed
- whether the current file contents match the intended normalized versions

## Verified Top-Level Workspace Areas

### `../ardtire-context/`

**Status:** verified present

Confirmed as the continuity and prompt-operating repo root.

### `../ardtire-source/`

**Status:** verified present

Confirmed as a sibling repo in the workspace.

### `../ardtire-docs/`

**Status:** verified present

Confirmed as a sibling repo in the workspace.

### `../docs/`

**Status:** verified present

Confirmed as a workspace-level supporting documentation directory.

### `../tooling/`

**Status:** verified present

Confirmed as a workspace-level tooling directory.

## Verified Context Repo Areas

### `CURRENT/`

**Status:** verified present

Confirmed visible files include:

- `ACTIVE_WORK.md`
- `BLOCKERS.md`
- `CURRENT_PHASE.md`
- `CURRENT_PRIORITIES.md`
- `HANDOFF_PACKET.md`
- `NEXT_ACTIONS.md`
- `OPEN_QUESTIONS.md`
- `RECENT_CHANGES.md`

### `SYSTEM/`

**Status:** verified present

Confirmed visible files include:

- `ARCHITECTURE_SUMMARY.md`
- `ARDTIRE_INTEGRATION_PROFILE.md`
- `AUTOMATION_BLUEPRINT.md`
- `DECISION_LOG_INDEX.md`
- `DOMAIN_SUMMARY.md`
- `IMPLEMENTATION_ORDER.md`
- `PROJECT_CONTEXT.md`
- `REPO_MAP.md`
- `SYSTEM_INVARIANTS.md`
- `WORKFLOW_MANIFEST.md`

### `SYNC/`

**Status:** verified present

Confirmed visible files include:

- `DOCS_SYNC_STATUS.md`
- `DRIFT_LOG.md`
- `LAST_VERIFIED_AREAS.md`
- `SOURCE_SYNC_STATUS.md`

### `SESSIONS/`

**Status:** verified present

Confirmed visible entries include:

- `INDEX.md`
- `2026/2026-04-05-session-01.md`
- `2026/2026-04-05-session-02.md`

### `TEMPLATES/`

**Status:** verified present

Confirmed visible files include:

- `ACTIVE_WORK_TEMPLATE.md`
- `CURRENT_PRIORITIES_TEMPLATE.md`
- `RECENT_CHANGES_TEMPLATE.md`
- `SESSION_HANDOFF_TEMPLATE.md`

## Verified Prompt-Library Areas

### `PROMPTS/`

**Status:** verified present

Confirmed as the visible prompt-library root inside `ardtire-context`.

### `PROMPTS/BOOTSTRAP_PROMPTS/`

**Status:** verified present

Confirmed visible files include:

- `00-NEW_CHAT_BOOTSTRAP.md`
- `01-RESUME_ACTIVE_WORK.md`
- `02-END_SESSION_STATE_CAPTURE.md`

### `PROMPTS/OPERATING_PROMPTS/`

**Status:** verified present

Confirmed visible numbered operating prompt files.

### `PROMPTS/WORKFLOW_PROMPTS/`

**Status:** verified present

Confirmed visible numbered workflow prompt files.

### `PROMPTS/TASK_PROMPTS/`

**Status:** verified present

Confirmed visible numbered task prompt files.

### `PROMPTS/USER_SHORTCUT_PROMPTS/`

**Status:** verified present

Confirmed visible numbered user shortcut prompt files.

### `PROMPTS/LEGACY_PROMPTS/`

**Status:** verified present

Confirmed visible files include:

- `NEW_CHAT_BOOTSTRAP.md`
- `IMPLEMENTATION_MODE.md`
- `DOCS_MODE.md`
- `CONTEXT_COMPILATION_MODE.md`
- `README.md`

### `BOOTSTRAP_PROMPTS/`

**Status:** verified present

Confirmed as a separate top-level directory inside `ardtire-context`.

## Verified Key File Presence

The following key files are verified as present by tree inspection:

- `README.md`
- `AI_RULES.md`
- `PROMPTS/index.md`
- `PROMPTS/WORKFLOW_STANDARD_PROMPTS_LIBRARY.md`
- `SYSTEM/REPO_MAP.md`
- `SYSTEM/WORKFLOW_MANIFEST.md`
- `SYSTEM/AUTOMATION_BLUEPRINT.md`
- `CURRENT/HANDOFF_PACKET.md`
- `CURRENT/RECENT_CHANGES.md`

## Not Yet Verified

The following remain unverified from the current evidence:

### File contents

Not yet verified for the current local bodies of the normalized target files.

### Application state

Not yet verified whether the chat-drafted replacement contents were actually written into local files.

### Commit state

Not yet verified whether any local changes were committed.

### Push state

Not yet verified whether any commits were pushed.

## Most Important Next Verification Targets

1. `PROMPTS/WORKFLOW_STANDARD_PROMPTS_LIBRARY.md`
2. `PROMPTS/index.md`
3. `BOOTSTRAP_PROMPTS/README.md`
4. `../tooling/scaffold-context-repo.sh`
5. `../tooling/expand-context-prompt-library.sh`

## Next Verification Method

The next stronger verification pass should inspect actual file bodies for the highest-risk normalized files rather than relying only on tree structure.

## Summary

As of the latest verification snapshot, the workspace structure is clear and the major directories and files are present.

What remains unverified is the actual content of the local files and whether the drafted canonicalization changes were applied.