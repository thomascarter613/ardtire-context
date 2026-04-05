---
id: sync-drift-log
title: Drift Log
doc_type: drift_report
status: current
repo_owner: context
canonical: false
generated: true
generation_method: llm-assisted
human_approval_required: false
last_reviewed: 2026-04-05
source_inputs:
  - source-docs drift checks
  - docs-source consistency checks
  - context staleness checks
related_files:
  - SYNC/SOURCE_SYNC_STATUS.md
  - SYNC/DOCS_SYNC_STATUS.md
  - CURRENT/HANDOFF_PACKET.md
---

# Drift Log

## Purpose

Record mismatches between:

- documented assumptions
- drafted chat output
- actual local workspace structure
- verified file contents
- commit/push reality

This file exists to make drift visible instead of letting it accumulate silently.

## Drift Rule

A drift entry should say:

- what the assumption or prior statement was
- what reality was later verified to be
- what kind of drift it is
- what follow-up action is needed

Do not use this file for vague worries.
Use it for concrete mismatches that matter.

## Current Open Drift Entries

### D-001 — Old `repos/...` path model drifted from actual workspace naming

**Drift type:** structure / naming drift

**Earlier assumption:**

The workspace was described using repo roots such as:

- `repos/context`
- `repos/source`
- `repos/docs`

**Later verified reality:**

The current workspace tree shows:

- `ardtire-context/`
- `ardtire-source/`
- `ardtire-docs/`

**Verification basis:**

Workspace tree inspection.

**Impact:**

Any docs, scripts, or continuity files still referring to the older `repos/...` model are structurally stale.

**Required follow-up:**

Normalize affected files and tooling to the verified `ardtire-*` repo roots.

**Status:**

Open until key files and scripts are verified to reflect the renamed roots.

---

### D-002 — Prompt-library legacy ownership assumption drifted from actual local placement

**Drift type:** prompt-library structure drift

**Earlier assumption:**

Legacy prompt material was treated as if it still lived primarily in top-level:

- `BOOTSTRAP_PROMPTS/`

**Later verified reality:**

The current workspace tree shows legacy prompt artifacts under:

- `PROMPTS/LEGACY_PROMPTS/`

A separate top-level:

- `BOOTSTRAP_PROMPTS/`

still exists, but the tree does not show it as the legacy archive owner.

**Verification basis:**

Workspace tree inspection.

**Impact:**

Older drafts or assumptions that still treat top-level `BOOTSTRAP_PROMPTS/` as the legacy prompt home are stale.

**Required follow-up:**

Normalize canonical and supporting docs so they explicitly treat:

- `PROMPTS/LEGACY_PROMPTS/` as the legacy archive
- top-level `BOOTSTRAP_PROMPTS/` as compatibility-only

**Status:**

Open until canonical files and tooling are verified to reflect this policy.

---

### D-003 — Prompt-library authority duplicated between canonical context repo and workspace docs

**Drift type:** authority drift

**Verified reality:**

Both of these files exist:

- `PROMPTS/WORKFLOW_STANDARD_PROMPTS_LIBRARY.md`
- `../../docs/WORKFLOW_STANDARD_PROMPT_LIBRARY.md`

**Why this is drift:**

Without an explicit subordination rule, the workspace can appear to have two authorities describing the same prompt library.

**Verification basis:**

Workspace tree inspection.

**Impact:**

Prompt-family ownership, numbering, and legacy policy can drift between canonical and explanatory documents.

**Required follow-up:**

Ensure the canonical files under `PROMPTS/` explicitly take precedence and the workspace-level `docs/` file is explanatory only.

**Status:**

Open until local file contents are verified to enforce that relationship.

---

### D-004 — File existence is verified, but file-body normalization is not

**Drift type:** verification drift

**Verified reality:**

The tree confirms the existence of the key target files, including:

- `README.md`
- `AI_RULES.md`
- `PROMPTS/index.md`
- `PROMPTS/WORKFLOW_STANDARD_PROMPTS_LIBRARY.md`
- `SYSTEM/REPO_MAP.md`
- `SYSTEM/WORKFLOW_MANIFEST.md`
- `SYSTEM/AUTOMATION_BLUEPRINT.md`
- `CURRENT/HANDOFF_PACKET.md`
- `CURRENT/RECENT_CHANGES.md`

**What remains unverified:**

Whether their current local contents match the normalized drafts produced in chat.

**Impact:**

Continuity files can accidentally describe intended state as if it were actual applied state.

**Required follow-up:**

Inspect the actual local file bodies or apply the drafted replacements, then update continuity files from verified reality.

**Status:**

Open.

---

### D-005 — Tooling may still encode superseded structure assumptions

**Drift type:** tooling drift

**Verified reality:**

Both helper scripts exist:

- `../../tooling/scaffold-context-repo.sh`
- `../../tooling/expand-context-prompt-library.sh`

**What remains unverified:**

Whether their contents already reflect:

- `ardtire-context`
- `PROMPTS/` as canonical prompt-library root
- `PROMPTS/LEGACY_PROMPTS/` as legacy archive
- top-level `BOOTSTRAP_PROMPTS/` as compatibility-only

**Impact:**

Even if documentation is normalized, old tooling can recreate stale structure or stale assumptions.

**Required follow-up:**

Verify or replace the script contents, then record the real applied state.

**Status:**

Open.

## Resolved Drift Entries

### None yet formally resolved

At the current verification level, the workspace structure is much clearer than before, but the critical content-level normalization work is not yet verified as applied.

## Verification Basis For Current Entries

The entries above are grounded in the latest workspace tree inspection, which can verify:

- presence
- placement
- naming
- visible structure

It cannot by itself verify:

- actual file bodies
- commit state
- push state
- whether chat-drafted replacements were applied

## Highest-Priority Drift To Resolve First

1. canonical prompt-library ownership drift
2. legacy prompt archive placement drift
3. tooling drift
4. continuity-doc content verification drift

## Resolution Rule

A drift entry should move from open to resolved only when the relevant reality has been explicitly verified, not merely drafted or assumed.

## Summary

The main drift in the workspace is no longer about directory structure alone.

The main remaining drift is between:

- the normalized model drafted in chat
- and the actual local file contents that still need to be verified or applied