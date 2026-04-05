---
id: system-automation-blueprint
title: Automation Blueprint
doc_type: automation_blueprint
status: draft
version: 1.0.0
repo_owner: context
authority_scope: cross-repo-automation-operating-model
canonical: true
generated: false
llm_authored: true
human_approval_required: true
change_control: approval-gated
supersedes: null
superseded_by: null
last_reviewed: 2026-04-05
related_files:
  - SYSTEM/WORKFLOW_MANIFEST.md
  - SYSTEM/DOCUMENT_METADATA_STANDARD.md
  - SYSTEM/DOCUMENT_LIFECYCLE_AND_VERSIONING_POLICY.md
  - SYSTEM/GITHUB_OPERATIONS_SPEC.md
  - SYSTEM/WORKFLOW_APPLY_AND_VERIFY_CHECKLIST.md
---
# Automation Blueprint

## Status

This document defines the intended automation model for the Ardtire workspace from the perspective of the canonical continuity repo.

It describes what automation should do, what it must not do, which repo owns which outcomes, and how automation should preserve the distinction between drafted, applied, committed, pushed, and verified state.

## Purpose

This blueprint exists to answer questions such as:

- what kinds of automation should exist in the workspace
- which repo or directory is authoritative for each kind of automated output
- what changes may be automated directly
- what changes should remain review-gated
- how automation should update continuity artifacts without overstating truth
- how cross-repo automation should avoid creating duplicate authority

## Workspace Authority Model

### `../ardtire-source/`

Canonical implementation authority.

Automation that affects runnable behavior, code, implementation configuration, or code-adjacent engineering truth must treat `ardtire-source` as the authoritative destination.

### `../ardtire-docs/`

Dedicated docs-repo / docs-site authority.

Automation that affects the docs site, docs-repo content, or documentation-site behavior must treat `ardtire-docs` as the authoritative destination.

### `../ardtire-context/`

Canonical continuity, handoff, and prompt-operating authority.

Automation that affects current-state continuity, workflow memory, prompt-library authority, verification records, or session handoff should treat `ardtire-context` as the authoritative destination.

### `../docs/`

Workspace-level supporting documentation.

Automation may update or generate explanatory/supporting material here, but this directory must not silently become the canonical authority for implementation truth, continuity truth, or prompt-library governance.

## Automation Design Principles

### 1. Preserve authority boundaries

Automation must write outputs into the correct authority layer.

### 2. Do not overclaim state

Automation must never imply that:
- drafted content is verified,
- local changes are committed,
- committed changes are pushed,
- or existence of a file proves the correctness of its contents.

### 3. Prefer explicit review for cross-cutting changes

The broader the impact, the stronger the review gate should be.

### 4. Keep continuity files high-signal

Automation in `ardtire-context` should improve continuity clarity, not produce noise.

### 5. Avoid duplicate governance

If a rule is canonically owned in one place, automation should update that place first and only update explanatory mirrors afterward.

## State Model

Every automation flow must preserve the distinction between:

- drafted in chat
- applied locally
- committed
- pushed
- verified

Automation logs, summaries, or continuity files must not blur these states together.

## Automation Domains

The workspace automation model is organized into six domains:

1. context maintenance automation
2. verification and drift automation
3. prompt-library automation
4. source-repo support automation
5. docs-repo support automation
6. reporting and summary automation

---

## 1. Context Maintenance Automation

These automations keep `ardtire-context` useful as a continuity layer.

### A-01 — Current-State Refresh

#### Purpose

Refresh continuity files that describe the current work state.

#### Typical Targets

- `CURRENT/ACTIVE_WORK.md`
- `CURRENT/CURRENT_PRIORITIES.md`
- `CURRENT/NEXT_ACTIONS.md`
- `CURRENT/RECENT_CHANGES.md`

#### Allowed Behavior

- compile known recent changes into continuity-friendly summaries
- update next actions after verified workflow milestones
- maintain continuity indexes

#### Constraints

- must not invent verification that did not happen
- must not silently rewrite accepted decisions
- must not promote speculative planning to durable truth without clear labeling

---

### A-02 — Session Artifact Maintenance

#### Purpose

Keep handoff and session-history artifacts consistent and usable.

#### Typical Targets

- `CURRENT/HANDOFF_PACKET.md`
- `SESSIONS/INDEX.md`
- `SESSIONS/YYYY/...`

#### Allowed Behavior

- prepare structured handoff packets
- append or index session records
- maintain readable continuity structure

#### Constraints

- must summarize durable outcomes, not raw transient reasoning
- must separate verified fact from proposed next step

---

## 2. Verification and Drift Automation

These automations reduce divergence between continuity assumptions and actual workspace state.

### A-03 — Drift Detection

#### Purpose

Detect mismatches between continuity assumptions and verified repo state.

#### Typical Targets

- `SYNC/DRIFT_LOG.md`
- `SYNC/LAST_VERIFIED_AREAS.md`

#### Allowed Behavior

- compare documented expectations against actual repo/file presence
- record stale assumptions or mismatches
- identify follow-up actions

#### Constraints

- detection is not the same as resolution
- automation should report drift explicitly rather than silently normalizing it

---

### A-04 — Source Sync Verification

#### Purpose

Verify continuity assumptions against `../ardtire-source/`.

#### Typical Targets

- `SYNC/SOURCE_SYNC_STATUS.md`
- `SYNC/LAST_VERIFIED_AREAS.md`

#### Allowed Behavior

- record which implementation assumptions were checked
- note where context repo summaries are outdated

#### Constraints

- must not move implementation authority into `ardtire-context`
- must not claim implementation correctness solely from file presence unless that is all that was checked

---

### A-05 — Docs Sync Verification

#### Purpose

Verify continuity assumptions against `../ardtire-docs/`.

#### Typical Targets

- `SYNC/DOCS_SYNC_STATUS.md`
- `SYNC/LAST_VERIFIED_AREAS.md`

#### Allowed Behavior

- record which docs assumptions were checked
- identify documentation continuity drift

#### Constraints

- must not move docs-site authority into `ardtire-context`
- must not treat explanatory workspace docs as the dedicated docs-repo authority

---

## 3. Prompt-Library Automation

These automations maintain the canonical prompt library.

### A-06 — Prompt-Library Scaffolding

#### Purpose

Scaffold or repair the canonical prompt-library structure under `ardtire-context`.

#### Current Supporting Tool

- `../tooling/scaffold-context-repo.sh`

#### Canonical Targets

- `PROMPTS/`
- `PROMPTS/BOOTSTRAP_PROMPTS/`
- `PROMPTS/OPERATING_PROMPTS/`
- `PROMPTS/WORKFLOW_PROMPTS/`
- `PROMPTS/TASK_PROMPTS/`
- `PROMPTS/USER_SHORTCUT_PROMPTS/`
- `PROMPTS/LEGACY_PROMPTS/`

#### Compatibility Target

- `BOOTSTRAP_PROMPTS/`

#### Constraints

- must treat `PROMPTS/` as the canonical root
- must treat `PROMPTS/LEGACY_PROMPTS/` as the legacy archive
- must keep top-level `BOOTSTRAP_PROMPTS/` compatibility-only
- must not create a second competing prompt-library root

---

### A-07 — Prompt-Library Expansion and Repair

#### Purpose

Expand or normalize prompt-library files while preserving the canonical family structure.

#### Current Supporting Tool

- `../tooling/expand-context-prompt-library.sh`

#### Typical Targets

- `PROMPTS/index.md`
- `PROMPTS/WORKFLOW_STANDARD_PROMPTS_LIBRARY.md`
- files in the active prompt families
- `PROMPTS/LEGACY_PROMPTS/README.md`
- `BOOTSTRAP_PROMPTS/README.md`

#### Constraints

- active prompt families are authoritative
- legacy prompts belong in `PROMPTS/LEGACY_PROMPTS/`
- workspace `../docs/WORKFLOW_STANDARD_PROMPT_LIBRARY.md` is explanatory only
- duplicate ownership between canonical and explanatory docs should be resolved, not tolerated

---

## 4. Source-Repo Support Automation

These automations support implementation work without violating repo boundaries.

### A-08 — Source Change Summary Generation

#### Purpose

Summarize meaningful source-repo changes for continuity use.

#### Typical Targets

- `CURRENT/RECENT_CHANGES.md`
- `SYNC/SOURCE_SYNC_STATUS.md`
- `CURRENT/NEXT_ACTIONS.md`

#### Allowed Behavior

- summarize source-repo deltas for continuity purposes
- record follow-up continuity actions
- surface implementation-impact summaries

#### Constraints

- summaries belong in `ardtire-context`
- implementation truth still belongs in `../ardtire-source/`
- automation must not silently redefine source behavior in continuity files

---

### A-09 — Source Downstream Readiness Advisory

#### Purpose

Assess whether source-side changes imply continuity or docs follow-up work.

#### Typical Outputs

- advisory summaries
- continuity follow-up actions
- review recommendations

#### Typical Targets

- `CURRENT/NEXT_ACTIONS.md`
- `CURRENT/OPEN_QUESTIONS.md`
- `SYNC/DRIFT_LOG.md`

#### Constraints

- advisory output must remain advisory
- must not auto-promote broad multi-repo changes as settled truth

---

## 5. Docs-Repo Support Automation

These automations support documentation work without violating repo boundaries.

### A-10 — Docs Change Summary Generation

#### Purpose

Summarize meaningful docs-repo changes for continuity use.

#### Typical Targets

- `CURRENT/RECENT_CHANGES.md`
- `SYNC/DOCS_SYNC_STATUS.md`

#### Allowed Behavior

- summarize docs-repo deltas
- identify continuity implications
- flag stale continuity assumptions

#### Constraints

- docs truth remains in `../ardtire-docs`
- workspace `../docs/` remains supporting material only

---

### A-11 — Docs Follow-Up Advisory

#### Purpose

Assess whether continuity or source changes imply required docs-side work.

#### Typical Outputs

- advisory summaries
- docs follow-up recommendations
- continuity updates

#### Constraints

- advisory is not authority
- automation must not use `ardtire-context` to redefine docs-site truth

---

## 6. Reporting and Summary Automation

These automations create structured views across the workspace.

### A-12 — Cross-Repo Readiness Summary

#### Purpose

Produce a continuity-oriented readiness snapshot across source, docs, and context layers.

#### Typical Targets

- `CURRENT/CURRENT_PRIORITIES.md`
- `CURRENT/NEXT_ACTIONS.md`
- `SYNC/LAST_VERIFIED_AREAS.md`

#### Allowed Behavior

- summarize readiness signals
- identify blockers and verification gaps
- highlight next cross-repo coordination needs

#### Constraints

- summaries must preserve uncertainty
- automation must not conceal missing verification

---

### A-13 — Impact Summary Generation

#### Purpose

Generate high-level impact summaries after meaningful changes.

#### Typical Targets

- `CURRENT/RECENT_CHANGES.md`
- `CURRENT/HANDOFF_PACKET.md`
- `SESSIONS/YYYY/...`

#### Allowed Behavior

- explain what changed
- explain why it matters
- identify likely next actions

#### Constraints

- impact summary must not impersonate acceptance or verification without evidence

## Automation Execution Model

The preferred execution model is:

1. inspect relevant current state
2. verify the relevant authority layer
3. generate or update the appropriate target artifact
4. preserve state labeling
5. log follow-up needs where appropriate

Automation should generally prefer:
- additive clarity,
- explicit summaries,
- and reviewable outputs

over opaque mutation.

## Write Policy by Change Type

### Safe-to-auto-apply candidates

These are reasonable candidates for direct automated updates when well-bounded:

- index refreshes
- session indexes
- continuity summaries clearly marked as generated
- compatibility READMEs
- supporting explanatory docs that are subordinate to canonical rules

### Review-gated candidates

These should usually require review before being treated as accepted truth:

- repo authority definitions
- workflow model changes
- automation policy changes
- prompt-library ownership changes
- major continuity rewrites
- cross-repo interpretation changes

### Never-implicitly-promote candidates

These must never be silently promoted by automation without explicit verification:

- implementation correctness claims
- pushed status claims
- accepted-decision claims
- “this is canonical now” claims that have not been intentionally adopted

## Tooling Relationship

The current workspace already includes these relevant local tools:

- `../tooling/scaffold-context-repo.sh`
- `../tooling/expand-context-prompt-library.sh` :contentReference[oaicite:1]{index=1}

These tools should be treated as workspace support tooling that operates in service of the canonical continuity repo.

They should:
- default to the real workspace layout
- preserve existing files unless explicitly overwriting
- reinforce the canonical `PROMPTS/` ownership model
- preserve `PROMPTS/LEGACY_PROMPTS/` as the legacy archive
- keep top-level `BOOTSTRAP_PROMPTS/` transitional only

## Conflict Resolution

If two automation outputs appear to conflict:

1. defer to the authoritative repo for the artifact type
2. prefer verified repo state over inferred state
3. prefer canonical prompt-library definitions over explanatory workspace docs
4. reconcile the conflict explicitly rather than allowing silent duplicate authority

## Summary

The Ardtire automation model is built around clear boundaries:

- `ardtire-source` owns implementation truth
- `ardtire-docs` owns dedicated docs-repo truth
- `ardtire-context` owns continuity, handoff, verification memory, and prompt-library authority
- workspace `docs/` supports understanding but does not govern canonical truth

Automation should strengthen those boundaries, reduce drift, preserve explicit state labeling, and keep the continuity layer genuinely useful.