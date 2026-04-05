## Standard Prompt Library for the Workflow

A standardized prompt set would improve the system in four major ways:

* reduce startup friction
* make ChatGPT behavior more consistent across sessions
* reduce prompt-writing fatigue for you
* make the workflow more teachable, repeatable, and auditable

Without a prompt library, too much of the system depends on you remembering how to ask for the right behavior each time. With a prompt library, the workflow becomes more like an operating system.

This document is the canonical definition of the Ardtire standardized prompt library.

If any workspace document describes the prompt library differently, this document and the files under `ardtire-context/PROMPTS/` take precedence.

## Canonical Authority

Canonical prompt-library authority lives under:

- `ardtire-context/PROMPTS/`

Within that authority area:

- this file defines the library model and ownership rules
- `index.md` defines the prompt-family map and maintenance guidance
- the family directories hold the actual active canonical prompt files

## Non-Canonical Supporting Documentation

The workspace-level document:

- `../../docs/WORKFLOW_STANDARD_PROMPT_LIBRARY.md`

is a supporting explainer only.

It may describe the prompt library for broader workspace understanding, but it is not authoritative for prompt-family structure, numbering, ownership, archive policy, or migration rules.

## Prompt-Library Model

The Ardtire standardized prompt library is organized by prompt function rather than by chat chronology.

The canonical active prompt families are:

- `BOOTSTRAP_PROMPTS/`
- `OPERATING_PROMPTS/`
- `WORKFLOW_PROMPTS/`
- `TASK_PROMPTS/`
- `USER_SHORTCUT_PROMPTS/`

The canonical legacy archive is:

- `LEGACY_PROMPTS/`

## Family Meanings

### `BOOTSTRAP_PROMPTS/`

Active numbered prompts used to start, resume, or cleanly close sessions.

### `OPERATING_PROMPTS/`

Active numbered prompts that define working mode, review mode, planning mode, sync mode, and similar operating behavior.

### `WORKFLOW_PROMPTS/`

Active numbered prompts that drive recurring workflow transitions such as population, refresh, logging, verification, and handoff.

### `TASK_PROMPTS/`

Active numbered prompts used for concrete execution tasks such as defining slices, writing files, reviewing repo state, and promoting accepted decisions.

### `USER_SHORTCUT_PROMPTS/`

Active numbered prompts intended as fast user-facing shortcuts into common actions.

### `LEGACY_PROMPTS/`

Retired, superseded, unnumbered, or migration-era prompt artifacts preserved for continuity and historical reference.

These files are not the active canonical prompts.

## Numbering Bands

The active canonical numbering bands are:

- `00-02` = bootstrap prompts
- `10-17` = operating prompts
- `20-27` = workflow prompts
- `30-37` = task prompts
- `40-44` = user shortcut prompts

These bands should remain stable unless there is an explicit accepted change to the library model.

## Legacy and Compatibility Rules

Legacy prompt artifacts must live under:

- `LEGACY_PROMPTS/`

The separate top-level directory:

- `../BOOTSTRAP_PROMPTS/`

is transitional compatibility material only.

It is not part of the canonical prompt-library ownership model and must not become a second active library root.

## Ownership Rules

- New active prompt files must be created under the correct numbered family inside `ardtire-context/PROMPTS/`.
- Retired or historical prompt artifacts must be preserved under `LEGACY_PROMPTS/`.
- The workspace-level `docs/` folder must not become a second authority owner of prompt-library rules.
- The top-level `../BOOTSTRAP_PROMPTS/` directory must remain compatibility-only or be removable later.
- The same prompt intent should not have competing active ownership in multiple directories.

## Maintenance Rules

When the prompt library changes:

1. update the canonical files under `ardtire-context/PROMPTS/` first
2. update `index.md` if family structure, ownership, or numbering guidance changed
3. update any supporting workspace documentation afterward
4. preserve superseded prompt artifacts under `LEGACY_PROMPTS/` when historical continuity matters
5. avoid silent drift between this document, `index.md`, and the actual prompt-family directories

## Canonical Reading Order

For understanding or maintaining the prompt library, read in this order:

1. this file
2. `index.md`
3. the relevant prompt-family directory
4. `LEGACY_PROMPTS/` only when historical or migration context is needed

## Summary

The Ardtire prompt library has one canonical home:

- `ardtire-context/PROMPTS/`

Within that home:

- active numbered prompts belong in the appropriate family directory
- legacy prompt artifacts belong in `LEGACY_PROMPTS/`
- workspace-level docs may explain the library, but they do not define it

## Where they should fit

The best place is inside the **context repo**, because prompts are part of the continuity and operating layer, not implementation truth and not published docs.

I would expand the prompt area from the current small set into a fuller structure like this:

```text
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
```

## Best prompt filenames to create

Here is the set I recommend, in write order.

### Bootstrap and session control

1. `BOOTSTRAP_PROMPTS/00-NEW_CHAT_BOOTSTRAP.md`
2. `BOOTSTRAP_PROMPTS/01-RESUME_ACTIVE_WORK.md`
3. `BOOTSTRAP_PROMPTS/02-END_SESSION_STATE_CAPTURE.md`

### Core operating modes

4. `OPERATING_PROMPTS/10-IMPLEMENTATION_MODE.md`
5. `OPERATING_PROMPTS/11-DOCS_MODE.md`
6. `OPERATING_PROMPTS/12-CONTEXT_COMPILATION_MODE.md`
7. `OPERATING_PROMPTS/13-REVIEW_AUDIT_MODE.md`
8. `OPERATING_PROMPTS/14-REPO_SYNC_MODE.md`
9. `OPERATING_PROMPTS/15-DECISION_MODE.md`
10. `OPERATING_PROMPTS/16-PLANNING_MODE.md`
11. `OPERATING_PROMPTS/17-DECOMPOSITION_MODE.md`

### Workflow prompts

12. `WORKFLOW_PROMPTS/20-FIRST_LIVE_POPULATION.md`
13. `WORKFLOW_PROMPTS/21-UPDATE_CURRENT_STATE.md`
14. `WORKFLOW_PROMPTS/22-REFRESH_SYSTEM_SUMMARIES.md`
15. `WORKFLOW_PROMPTS/23-LOG_RECENT_CHANGES.md`
16. `WORKFLOW_PROMPTS/24-UPDATE_HANDOFF_PACKET.md`
17. `WORKFLOW_PROMPTS/25-CHECK_DRIFT.md`
18. `WORKFLOW_PROMPTS/26-VERIFY_SOURCE_TRUTH.md`
19. `WORKFLOW_PROMPTS/27-VERIFY_DOCS_TRUTH.md`

### Task execution prompts

20. `TASK_PROMPTS/30-DEFINE_NEXT_SLICE.md`
21. `TASK_PROMPTS/31-WRITE_REPO_READY_FILE.md`
22. `TASK_PROMPTS/32-WRITE_BATCH_OF_FILES.md`
23. `TASK_PROMPTS/33-REVIEW_EXISTING_REPO_STATE.md`
24. `TASK_PROMPTS/34-PROMOTE_ACCEPTED_DECISIONS.md`
25. `TASK_PROMPTS/35-GENERATE_SESSION_RECORD.md`
26. `TASK_PROMPTS/36-POPULATE_REPO_MAP.md`
27. `TASK_PROMPTS/37-POPULATE_DECISION_INDEX.md`

### Fast user-facing shortcuts

28. `USER_SHORTCUT_PROMPTS/40-QUICK_RESUME.md`
29. `USER_SHORTCUT_PROMPTS/41-QUICK_IMPLEMENT.md`
30. `USER_SHORTCUT_PROMPTS/42-QUICK_DOCS_UPDATE.md`
31. `USER_SHORTCUT_PROMPTS/43-QUICK_SYNC_CHECK.md`
32. `USER_SHORTCUT_PROMPTS/44-QUICK_CLOSE_SESSION.md`

## Which are most valuable first

If you do not want to write all of them immediately, the highest-value first ten are:

1. `BOOTSTRAP_PROMPTS/00-NEW_CHAT_BOOTSTRAP.md`
2. `BOOTSTRAP_PROMPTS/01-RESUME_ACTIVE_WORK.md`
3. `BOOTSTRAP_PROMPTS/02-END_SESSION_STATE_CAPTURE.md`
4. `OPERATING_PROMPTS/10-IMPLEMENTATION_MODE.md`
5. `OPERATING_PROMPTS/11-DOCS_MODE.md`
6. `OPERATING_PROMPTS/12-CONTEXT_COMPILATION_MODE.md`
7. `OPERATING_PROMPTS/13-REVIEW_AUDIT_MODE.md`
8. `WORKFLOW_PROMPTS/20-FIRST_LIVE_POPULATION.md`
9. `WORKFLOW_PROMPTS/25-CHECK_DRIFT.md`
10. `USER_SHORTCUT_PROMPTS/44-QUICK_CLOSE_SESSION.md`

## What each category is for

`BOOTSTRAP_PROMPTS/` should contain prompts that start or restart a session correctly.

`OPERATING_PROMPTS/` should contain prompts that put ChatGPT into a specific behavioral mode.

`WORKFLOW_PROMPTS/` should contain prompts for recurring process steps in the life of the project.

`TASK_PROMPTS/` should contain prompts for specific work products or actions.

`USER_SHORTCUT_PROMPTS/` should contain short, practical prompts you can fire quickly without thinking much.

## My recommendation

Yes, you should absolutely have a standardized prompt library, and it should live in the **context repo** as part of the operating system for the project.

The best next file to write is:

`OPERATING_PROMPTS/13-REVIEW_AUDIT_MODE.md`

because that is the most important missing core mode after the prompts you already have.
