---
id: system-workflow-manifest
title: Workflow Manifest
doc_type: workflow_manifest
status: draft
version: 1.0.0
repo_owner: context
authority_scope: cross-repo-workflow-inventory
canonical: true
generated: false
llm_authored: true
human_approval_required: true
change_control: approval-gated
supersedes: null
superseded_by: null
last_reviewed: 2026-04-05
related_files:
  - SYSTEM/AUTOMATION_BLUEPRINT.md
  - SYSTEM/DOCUMENT_METADATA_STANDARD.md
  - SYSTEM/DOCUMENT_LIFECYCLE_AND_VERSIONING_POLICY.md
  - SYSTEM/GITHUB_OPERATIONS_SPEC.md
  - SYSTEM/WORKFLOW_APPLY_AND_VERIFY_CHECKLIST.md
---
# Workflow Manifest

## Status

This document defines the named workflow model for the Ardtire workspace from the perspective of the canonical continuity repo.

It describes how work should move through the continuity layer, how repo authority boundaries should be respected, and how state should be updated as work progresses.

## Purpose

This manifest exists to answer questions such as:

- what workflows exist in the workspace
- what each workflow is for
- which repo or directory is authoritative for each kind of output
- what continuity artifacts should be updated during each workflow
- how to prevent drift between chat, local files, commits, and verified reality

## Top-Level Authority Model

### `../ardtire-source/`

Canonical implementation authority.

Use this repo for:
- runnable source code
- implementation behavior
- engineering artifacts that define system behavior

### `../ardtire-docs/`

Dedicated docs-repo / docs-site authority.

Use this repo for:
- docs-site code
- docs-site content
- dedicated documentation-repo deliverables

### `../ardtire-context/`

Canonical continuity, handoff, and prompt-operating authority.

Use this repo for:
- current-state continuity
- session handoff
- durable workflow memory
- prompt-library authority
- verification notes
- drift tracking
- continuity-oriented summaries and indexes

### `../docs/`

Workspace-level supporting documentation.

Use this area for:
- supporting explanations
- operating-model notes
- automation explainers
- workspace-oriented reference material

Do not use this area as the canonical authority for implementation, continuity, or prompt-library rules.

## State Model

Every workflow in this manifest must preserve the difference between:

- drafted in chat
- applied locally
- committed
- pushed
- verified

These states must never be conflated.

## Workflow Groups

The Ardtire workspace uses five major workflow groups:

1. continuity workflows
2. verification workflows
3. prompt-library workflows
4. implementation-support workflows
5. session-transition workflows

---

## 1. Continuity Workflows

These workflows keep `ardtire-context` useful as the durable working-memory layer.

### WF-01 — First Live Population

#### Purpose

Populate the context repo from a real existing workspace state for the first time or after a major reset.

#### Inputs

- actual workspace structure
- existing repo files
- accepted operating assumptions
- verified current priorities

#### Primary Outputs

- `CURRENT/` populated
- `SYSTEM/` populated
- `SYNC/` initialized
- `PROMPTS/` aligned to the canonical model where needed

#### Authority

- continuity outputs belong in `ardtire-context`
- implementation truth still belongs in `ardtire-source`
- docs-site truth still belongs in `ardtire-docs`

#### Typical Files Updated

- `CURRENT/ACTIVE_WORK.md`
- `CURRENT/CURRENT_PRIORITIES.md`
- `CURRENT/HANDOFF_PACKET.md`
- `SYSTEM/PROJECT_CONTEXT.md`
- `SYSTEM/REPO_MAP.md`
- `SYNC/LAST_VERIFIED_AREAS.md`

---

### WF-02 — Update Current State

#### Purpose

Refresh the `CURRENT/` layer so it reflects the present slice of work.

#### Inputs

- latest verified repo state
- latest accepted priorities
- latest blockers and open questions

#### Primary Outputs

- refreshed current-state files

#### Typical Files Updated

- `CURRENT/ACTIVE_WORK.md`
- `CURRENT/BLOCKERS.md`
- `CURRENT/CURRENT_PHASE.md`
- `CURRENT/CURRENT_PRIORITIES.md`
- `CURRENT/NEXT_ACTIONS.md`
- `CURRENT/OPEN_QUESTIONS.md`

#### Rule

Do not use this workflow to rewrite durable system summaries unless the system understanding itself has changed.

---

### WF-03 — Refresh System Summaries

#### Purpose

Refresh durable summaries when the stable understanding of the system has changed.

#### Inputs

- accepted decisions
- verified repo structure
- updated operating model
- durable domain or architecture changes

#### Primary Outputs

- refreshed `SYSTEM/` documents

#### Typical Files Updated

- `SYSTEM/ARCHITECTURE_SUMMARY.md`
- `SYSTEM/ARDTIRE_INTEGRATION_PROFILE.md`
- `SYSTEM/AUTOMATION_BLUEPRINT.md`
- `SYSTEM/DOMAIN_SUMMARY.md`
- `SYSTEM/IMPLEMENTATION_ORDER.md`
- `SYSTEM/PROJECT_CONTEXT.md`
- `SYSTEM/REPO_MAP.md`
- `SYSTEM/WORKFLOW_MANIFEST.md`

#### Rule

Do not use this workflow for temporary session chatter or speculative planning notes.

---

### WF-04 — Log Recent Changes

#### Purpose

Capture meaningful recent changes in a continuity-friendly form.

#### Inputs

- drafted changes
- local applied changes
- commit activity
- verified repo deltas

#### Primary Outputs

- updated recent-changes record

#### Typical Files Updated

- `CURRENT/RECENT_CHANGES.md`
- optionally `SYNC/DRIFT_LOG.md`

#### Rule

Each change entry should clearly indicate whether it is drafted, applied locally, committed, pushed, or verified.

---

## 2. Verification Workflows

These workflows reduce drift between assumptions and reality.

### WF-05 — Check Drift

#### Purpose

Detect and record drift between continuity assumptions and actual repo state.

#### Inputs

- current continuity files
- real file-system or repo inspection
- known recent work

#### Primary Outputs

- drift findings
- corrected assumptions
- next repair actions

#### Typical Files Updated

- `SYNC/DRIFT_LOG.md`
- `SYNC/LAST_VERIFIED_AREAS.md`
- `CURRENT/OPEN_QUESTIONS.md`
- `CURRENT/NEXT_ACTIONS.md`

#### Rule

Prefer explicit uncertainty over false certainty.

---

### WF-06 — Verify Source Truth

#### Purpose

Verify implementation-related assumptions against `ardtire-source`.

#### Inputs

- implementation claims
- real source repo inspection
- current continuity assumptions

#### Primary Outputs

- source-truth verification notes
- corrected continuity assumptions where needed

#### Typical Files Updated

- `SYNC/SOURCE_SYNC_STATUS.md`
- `SYNC/LAST_VERIFIED_AREAS.md`
- optionally `CURRENT/RECENT_CHANGES.md`

#### Authority Rule

This workflow verifies implementation truth but does not relocate implementation authority into `ardtire-context`.

---

### WF-07 — Verify Docs Truth

#### Purpose

Verify documentation-repo assumptions against `ardtire-docs`.

#### Inputs

- documentation claims
- docs-repo inspection
- current continuity assumptions

#### Primary Outputs

- docs-truth verification notes
- corrected continuity assumptions where needed

#### Typical Files Updated

- `SYNC/DOCS_SYNC_STATUS.md`
- `SYNC/LAST_VERIFIED_AREAS.md`
- optionally `CURRENT/RECENT_CHANGES.md`

#### Authority Rule

This workflow verifies docs truth but does not relocate docs-site authority into `ardtire-context`.

---

## 3. Prompt-Library Workflows

These workflows govern the canonical prompt library.

### WF-08 — Maintain Prompt Library

#### Purpose

Create, refine, rename, or normalize canonical prompt-library assets.

#### Canonical Authority Root

- `PROMPTS/`

#### Active Canonical Families

- `PROMPTS/BOOTSTRAP_PROMPTS/`
- `PROMPTS/OPERATING_PROMPTS/`
- `PROMPTS/WORKFLOW_PROMPTS/`
- `PROMPTS/TASK_PROMPTS/`
- `PROMPTS/USER_SHORTCUT_PROMPTS/`

#### Legacy Archive

- `PROMPTS/LEGACY_PROMPTS/`

#### Supporting But Non-Canonical Explainer

- `../docs/WORKFLOW_STANDARD_PROMPT_LIBRARY.md`

#### Transitional Compatibility Directory

- `BOOTSTRAP_PROMPTS/`

#### Primary Outputs

- canonical prompt files
- prompt-library definitions
- compatibility notes
- legacy archive updates

#### Typical Files Updated

- `PROMPTS/index.md`
- `PROMPTS/WORKFLOW_STANDARD_PROMPTS_LIBRARY.md`
- files in the active prompt families
- `PROMPTS/LEGACY_PROMPTS/README.md`
- `BOOTSTRAP_PROMPTS/README.md`

#### Rules

- new active prompts must be created under the correct numbered family in `PROMPTS/`
- legacy prompt artifacts must be preserved under `PROMPTS/LEGACY_PROMPTS/`
- top-level `BOOTSTRAP_PROMPTS/` must remain compatibility-only
- workspace `docs/` may explain the library but must not become its governing authority

---

### WF-09 — Archive Legacy Prompt Material

#### Purpose

Retire prompt artifacts without losing historical continuity.

#### Inputs

- superseded prompt files
- replaced unnumbered prompts
- migration-era prompt artifacts

#### Primary Outputs

- archived legacy prompt files
- explicit references to canonical replacements

#### Typical Files Updated

- `PROMPTS/LEGACY_PROMPTS/README.md`
- legacy prompt files under `PROMPTS/LEGACY_PROMPTS/`
- optionally `CURRENT/RECENT_CHANGES.md`

#### Rule

A retired prompt should not continue to compete with its canonical replacement for active ownership.

---

## 4. Implementation-Support Workflows

These workflows support implementation progress without violating repo boundaries.

### WF-10 — Define Next Slice

#### Purpose

Define the next bounded, high-value unit of work.

#### Inputs

- current priorities
- blockers
- verified repo state
- accepted decisions

#### Primary Outputs

- a concrete next slice with boundaries and done criteria

#### Typical Files Updated

- `CURRENT/ACTIVE_WORK.md`
- `CURRENT/CURRENT_PRIORITIES.md`
- `CURRENT/NEXT_ACTIONS.md`

#### Rule

A slice should be small enough to execute clearly and large enough to matter.

---

### WF-11 — Write Repo-Ready File

#### Purpose

Draft one full repo-ready file for the appropriate authority layer.

#### Inputs

- verified target path
- relevant authority rules
- accepted scope and decisions

#### Primary Outputs

- one full draft file

#### Typical Targets

- `ardtire-context` continuity files
- `ardtire-source` implementation files
- `ardtire-docs` docs-repo files
- `docs/` supporting explanation files

#### Rule

Always state whether the output is:
- drafted in chat only
- applied locally
- committed
- pushed
- verified

---

### WF-12 — Write Related File Batch

#### Purpose

Draft a coherent set of tightly related files when one-file-at-a-time work is too fragmented.

#### Inputs

- a bounded multi-file objective
- verified structure
- accepted scope

#### Primary Outputs

- a related file batch with consistent authority handling

#### Rule

Use this workflow only when the files are meaningfully coupled.

---

## 5. Session-Transition Workflows

These workflows make chat-to-chat continuity reliable.

### WF-13 — Update Handoff Packet

#### Purpose

Prepare the repo for a clean next session.

#### Inputs

- current work state
- recent changes
- verified blockers
- next recommended action

#### Primary Outputs

- refreshed handoff packet

#### Typical Files Updated

- `CURRENT/HANDOFF_PACKET.md`
- `CURRENT/NEXT_ACTIONS.md`
- `CURRENT/RECENT_CHANGES.md`

#### Rule

Separate verified facts from proposed next steps.

---

### WF-14 — Generate Session Record

#### Purpose

Archive a meaningful work block into session history.

#### Inputs

- what happened
- what changed
- what was verified
- what remains unresolved

#### Primary Outputs

- a dated session record

#### Typical Files Updated

- `SESSIONS/INDEX.md`
- `SESSIONS/YYYY/YYYY-MM-DD-session-XX.md`

#### Rule

A session record should summarize durable outcomes, not raw transient reasoning.

---

### WF-15 — End Session State Capture

#### Purpose

Close a session cleanly so the next session can resume with minimal ambiguity.

#### Inputs

- active work state
- current priorities
- known blockers
- verified changes

#### Primary Outputs

- clean stop-state continuity

#### Typical Files Updated

- `CURRENT/HANDOFF_PACKET.md`
- `CURRENT/ACTIVE_WORK.md`
- `CURRENT/CURRENT_PRIORITIES.md`
- `CURRENT/RECENT_CHANGES.md`

#### Rule

The next session should be able to restart from these files without reconstructing the whole conversation.

## Workflow Ordering Guidance

The usual operating order is:

1. verify relevant state
2. define or confirm the current slice
3. draft or update the needed file(s)
4. refresh continuity artifacts
5. log recent changes
6. update handoff material
7. archive a session record when the work block is meaningful

Not every session needs every workflow, but continuity and verification should never be skipped casually.

## Conflict Resolution

If two workflows appear to produce conflicting outputs:

1. defer to the authoritative repo for the artifact in question
2. prefer verified repo state over unverified assumptions
3. prefer canonical prompt-library files over workspace-level explainers
4. reconcile duplicate ownership rather than letting it persist

## Summary

The Ardtire workflow model is built around clear repo authority boundaries and disciplined continuity management:

- `ardtire-source` owns implementation truth
- `ardtire-docs` owns dedicated docs-site truth
- `ardtire-context` owns continuity, handoff, verification memory, and prompt-library authority
- workspace `docs/` supports understanding but does not govern the canonical layers

Within `ardtire-context`, workflows should keep current state useful, system summaries durable, verification explicit, prompt-library ownership clean, and session transitions easy to resume.