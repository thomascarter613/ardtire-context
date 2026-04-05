# Prompt Library Index

## Purpose

This directory is the canonical home of the Ardtire standardized prompt library.

If there is any conflict between prompt-library descriptions in different parts of the workspace, the files in this directory take precedence.

This file is the index for the standardized prompt library used by the context repository.

Its job is to help a user or future chat quickly answer:

- what prompt categories exist
- which prompt should be used for a given workflow moment
- where the maintained prompt library lives
- which older prompt locations are legacy
- what the shortest path is from intent to the right prompt file

The canonical maintained prompt library lives under:

```text
PROMPTS/
````
## Canonical Authority

The canonical prompt-library definition lives here:

- `WORKFLOW_STANDARD_PROMPTS_LIBRARY.md`

The canonical prompt files also live here, under the numbered prompt families in this directory.

## Non-Canonical Supporting Documentation

The workspace-level document:

- `../../docs/WORKFLOW_STANDARD_PROMPT_LIBRARY.md`

is a supporting explainer only.

It may describe the prompt library for broader workspace understanding, but it is not the authority source for prompt-family structure, numbering, ownership, or legacy policy.

---

## Prompt Library Structure

```text
PROMPTS/
├── BOOTSTRAP_PROMPTS/
├── OPERATING_PROMPTS/
├── WORKFLOW_PROMPTS/
├── TASK_PROMPTS/
├── USER_SHORTCUT_PROMPTS/
├── index.md
└── WORKFLOW_STANDARD_PROMPTS_LIBRARY.md
```

### Active canonical families

- `BOOTSTRAP_PROMPTS/`
- `OPERATING_PROMPTS/`
- `WORKFLOW_PROMPTS/`
- `TASK_PROMPTS/`
- `USER_SHORTCUT_PROMPTS/`

### Legacy archive

- `LEGACY_PROMPTS/`

## Numbering Bands

- `00-02` = bootstrap prompts
- `10-17` = operating prompts
- `20-27` = workflow prompts
- `30-37` = task prompts
- `40-44` = user shortcut prompts

BOOTSTRAP_PROMPTS/
  00-NEW_CHAT_BOOTSTRAP.md
  01-RESUME_ACTIVE_WORK.md
  02-END_SESSION_STATE_CAPTURE.md

OPERATING_PROMPTS/
  10-IMPLEMENTATION_MODE.md
  11-DOCS_MODE.md
  12-CONTEXT_COMPILATION_MODE.md
  13-REVIEW_AUDIT_MODE.md
  14-REPO_SYNC_MODE.md
  15-DECISION_MODE.md
  16-PLANNING_MODE.md
  17-DECOMPOSITION_MODE.md

WORKFLOW_PROMPTS/
  20-FIRST_LIVE_POPULATION.md
  21-UPDATE_CURRENT_STATE.md
  22-REFRESH_SYSTEM_SUMMARIES.md
  23-LOG_RECENT_CHANGES.md
  24-UPDATE_HANDOFF_PACKET.md
  25-CHECK_DRIFT.md
  26-VERIFY_SOURCE_TRUTH.md
  27-VERIFY_DOCS_TRUTH.md

TASK_PROMPTS/
  30-DEFINE_NEXT_SLICE.md
  31-WRITE_REPO_READY_FILE.md
  32-WRITE_BATCH_OF_FILES.md
  33-REVIEW_EXISTING_REPO_STATE.md
  34-PROMOTE_ACCEPTED_DECISIONS.md
  35-GENERATE_SESSION_RECORD.md
  36-POPULATE_REPO_MAP.md
  37-POPULATE_DECISION_INDEX.md

USER_SHORTCUT_PROMPTS/
  40-QUICK_RESUME.md
  41-QUICK_IMPLEMENT.md
  42-QUICK_DOCS_UPDATE.md
  43-QUICK_SYNC_CHECK.md
  44-QUICK_CLOSE_SESSION.md


---

## Category Guide

### `BOOTSTRAP_PROMPTS/`

Use when you need to:

* start a new chat correctly
* resume current work
* close a session correctly

Files:

* `BOOTSTRAP_PROMPTS/00-NEW_CHAT_BOOTSTRAP.md`
* `BOOTSTRAP_PROMPTS/01-RESUME_ACTIVE_WORK.md`
* `BOOTSTRAP_PROMPTS/02-END_SESSION_STATE_CAPTURE.md`

### `OPERATING_PROMPTS/`

Use when you need to put ChatGPT into a specific execution mode.

Files:

* `OPERATING_PROMPTS/10-IMPLEMENTATION_MODE.md`
* `OPERATING_PROMPTS/11-DOCS_MODE.md`
* `OPERATING_PROMPTS/12-CONTEXT_COMPILATION_MODE.md`
* `OPERATING_PROMPTS/13-REVIEW_AUDIT_MODE.md`
* `OPERATING_PROMPTS/14-REPO_SYNC_MODE.md`
* `OPERATING_PROMPTS/15-DECISION_MODE.md`
* `OPERATING_PROMPTS/16-PLANNING_MODE.md`
* `OPERATING_PROMPTS/17-DECOMPOSITION_MODE.md`

### `WORKFLOW_PROMPTS/`

Use when you need to perform a recurring project workflow operation.

Files:

* `WORKFLOW_PROMPTS/20-FIRST_LIVE_POPULATION.md`
* `WORKFLOW_PROMPTS/21-UPDATE_CURRENT_STATE.md`
* `WORKFLOW_PROMPTS/22-REFRESH_SYSTEM_SUMMARIES.md`
* `WORKFLOW_PROMPTS/23-LOG_RECENT_CHANGES.md`
* `WORKFLOW_PROMPTS/24-UPDATE_HANDOFF_PACKET.md`
* `WORKFLOW_PROMPTS/25-CHECK_DRIFT.md`
* `WORKFLOW_PROMPTS/26-VERIFY_SOURCE_TRUTH.md`
* `WORKFLOW_PROMPTS/27-VERIFY_DOCS_TRUTH.md`

### `TASK_PROMPTS/`

Use when you need a bounded task output.

Files:

* `TASK_PROMPTS/30-DEFINE_NEXT_SLICE.md`
* `TASK_PROMPTS/31-WRITE_REPO_READY_FILE.md`
* `TASK_PROMPTS/32-WRITE_BATCH_OF_FILES.md`
* `TASK_PROMPTS/33-REVIEW_EXISTING_REPO_STATE.md`
* `TASK_PROMPTS/34-PROMOTE_ACCEPTED_DECISIONS.md`
* `TASK_PROMPTS/35-GENERATE_SESSION_RECORD.md`
* `TASK_PROMPTS/36-POPULATE_REPO_MAP.md`
* `TASK_PROMPTS/37-POPULATE_DECISION_INDEX.md`

### `USER_SHORTCUT_PROMPTS/`

Use when you want a fast, low-friction prompt for common actions.

Files:

* `USER_SHORTCUT_PROMPTS/40-QUICK_RESUME.md`
* `USER_SHORTCUT_PROMPTS/41-QUICK_IMPLEMENT.md`
* `USER_SHORTCUT_PROMPTS/42-QUICK_DOCS_UPDATE.md`
* `USER_SHORTCUT_PROMPTS/43-QUICK_SYNC_CHECK.md`
* `USER_SHORTCUT_PROMPTS/44-QUICK_CLOSE_SESSION.md`

---

## Quick Prompt Selection Guide

### Start a fresh chat

Use:

* `BOOTSTRAP_PROMPTS/00-NEW_CHAT_BOOTSTRAP.md`

### Resume current work

Use:

* `BOOTSTRAP_PROMPTS/01-RESUME_ACTIVE_WORK.md`
* or `USER_SHORTCUT_PROMPTS/40-QUICK_RESUME.md`

### Close a session

Use:

* `BOOTSTRAP_PROMPTS/02-END_SESSION_STATE_CAPTURE.md`
* or `USER_SHORTCUT_PROMPTS/44-QUICK_CLOSE_SESSION.md`

### Do implementation work

Use:

* `OPERATING_PROMPTS/10-IMPLEMENTATION_MODE.md`
* or `USER_SHORTCUT_PROMPTS/41-QUICK_IMPLEMENT.md`

### Do docs work

Use:

* `OPERATING_PROMPTS/11-DOCS_MODE.md`
* or `USER_SHORTCUT_PROMPTS/42-QUICK_DOCS_UPDATE.md`

### Update continuity artifacts

Use:

* `OPERATING_PROMPTS/12-CONTEXT_COMPILATION_MODE.md`

### Audit or inspect

Use:

* `OPERATING_PROMPTS/13-REVIEW_AUDIT_MODE.md`

### Sync repos or check alignment

Use:

* `OPERATING_PROMPTS/14-REPO_SYNC_MODE.md`
* `WORKFLOW_PROMPTS/25-CHECK_DRIFT.md`
* or `USER_SHORTCUT_PROMPTS/43-QUICK_SYNC_CHECK.md`

### Clarify or formalize a decision

Use:

* `OPERATING_PROMPTS/15-DECISION_MODE.md`

### Make a plan

Use:

* `OPERATING_PROMPTS/16-PLANNING_MODE.md`

### Break something into smaller pieces

Use:

* `OPERATING_PROMPTS/17-DECOMPOSITION_MODE.md`

### Write one file

Use:

* `TASK_PROMPTS/31-WRITE_REPO_READY_FILE.md`

### Write a bounded file batch

Use:

* `TASK_PROMPTS/32-WRITE_BATCH_OF_FILES.md`

### Review what is currently in a repo

Use:

* `TASK_PROMPTS/33-REVIEW_EXISTING_REPO_STATE.md`

---

## Relationship to Legacy Prompts

Older unnumbered prompt files still exist outside this library under:

```text
../BOOTSTRAP_PROMPTS/
```

Those files should be treated as legacy or transitional unless explicitly kept active.

The maintained prompt library going forward should be:

```text
PROMPTS/
```

If a conflict exists between an older legacy prompt and a maintained numbered prompt, prefer the maintained numbered prompt.

---


## Directory Meanings

### `BOOTSTRAP_PROMPTS/`

Holds the active numbered canonical bootstrap prompts.

### `OPERATING_PROMPTS/`

Holds the active numbered operating-mode prompts.

### `WORKFLOW_PROMPTS/`

Holds the active numbered workflow prompts.

### `TASK_PROMPTS/`

Holds the active numbered task-execution prompts.

### `USER_SHORTCUT_PROMPTS/`

Holds the active numbered user shortcut prompts.

### `LEGACY_PROMPTS/`

Holds retired, superseded, unnumbered, or migration-era prompt artifacts that are preserved for continuity but are not the active canonical prompt files.

## Top-Level Compatibility Directory

The separate top-level directory:

- `../BOOTSTRAP_PROMPTS/`

is transitional compatibility material only.

It is **not** part of the canonical prompt-library ownership model and must not become a second active prompt tree.

## Rules

- Add new active prompts only under the correct numbered family in this directory.
- Preserve legacy prompt artifacts only under `LEGACY_PROMPTS/`.
- Do not place new active prompt files in `LEGACY_PROMPTS/`.
- Do not place new prompt-library authority rules in `../../docs/`.
- Do not use `../BOOTSTRAP_PROMPTS/` as a second library root.
- Keep filenames explicit, stable, and boring.
- Update this index when family structure or ownership rules materially change.

## Operating Rule

When evolving the prompt library:

1. update the canonical files in `ardtire-context/PROMPTS/` first
2. update any supporting workspace documentation afterward
3. avoid duplicate ownership of the same rule in multiple places

## Canonical Reading Order

For prompt-library understanding and maintenance, read in this order:

1. `WORKFLOW_STANDARD_PROMPTS_LIBRARY.md`
2. this file
3. the relevant prompt-family directory
4. `LEGACY_PROMPTS/` only when historical or migration context is needed


---

## Maintenance Notes

Update this file when:

* prompt categories change
* a new maintained prompt is added
* a prompt is retired or moved
* the legacy prompt situation changes materially
* a faster selection guide would help reduce workflow friction

This file should stay simple, navigational, and easy to scan.