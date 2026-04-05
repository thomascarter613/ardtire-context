---
id: system-github-operations-spec
title: GitHub Operations Spec
doc_type: system_spec
status: draft
version: 1.0.0
repo_owner: context
authority_scope: cross-repo-github-operations-policy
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
  - SYSTEM/AUTOMATION_BLUEPRINT.md
  - SYSTEM/DOCUMENT_METADATA_STANDARD.md
  - SYSTEM/DOCUMENT_LIFECYCLE_AND_VERSIONING_POLICY.md
  - SYSTEM/WORKFLOW_APPLY_AND_VERIFY_CHECKLIST.md
---
# GitHub Operations Spec

## Purpose

This document defines the canonical GitHub operating policy required by the three-repo workflow system.

It covers:

- required PR labels
- required status checks
- branch protection recommendations
- merge policy
- review policy
- path sensitivity policy
- rollout order for enabling protections

This document is normative for repository administration and workflow wiring.

---

## Scope

This spec applies to:

- source repo
- docs repo
- context repo

It assumes:

- protected default branches
- PR-based merges
- GitHub Actions as the workflow runner
- a solo-first operating posture with team-grade control boundaries

---

## Core Operating Rules

### 1. No direct pushes to protected branches

All canonical changes should land through PRs.

### 2. Required checks are repo-specific

A repo should only require checks that it actually owns and has actually run successfully.

### 3. Labels are control inputs

Labels are not decorative. They are part of triage, review signaling, and automation control.

### 4. Drafted automation is not active automation

A check name should not be configured as required until the workflow exists in the intended repo, has been pushed, and has been observed successfully by GitHub.

### 5. Approval-gated paths stay approval-gated

Automation must not be allowed to bypass policy-bearing review requirements.

---

## Repository-Specific Authority Reminder

### Source repo
Owns implementation truth.

### Docs repo
Owns documentation publishing truth.

### Context repo
Owns continuity truth and cross-repo operating control documents.

GitHub policy must preserve those boundaries rather than flatten them.

---

## Required PR Labels

The following labels should exist across all three repos.

## Repository scope labels
- `repo:source`
- `repo:docs`
- `repo:context`

Use to identify which repo a PR belongs to.

---

## Change-class labels
- `change:implementation`
- `change:docs-canon`
- `change:context-canon`
- `change:workflow`
- `change:generated`
- `change:policy`
- `change:metadata`
- `change:lifecycle`

These classify what kind of truth is being changed.

---

## Impact labels
- `impact:source`
- `impact:docs`
- `impact:context`

Use when a change has downstream implications for another repo.

---

## Review requirement labels
- `review:source-required`
- `review:docs-required`
- `review:context-required`

Use when a downstream review gate should apply.

---

## Automation-behavior labels
- `automation:advisory-only`
- `automation:open-pr`
- `automation:auto-commit-eligible`
- `automation:human-approval-required`

Use when automation behavior needs explicit classification.

---

## State labels
- `state:ready`
- `state:blocked`
- `state:needs-review`
- `state:needs-followup`

Use to standardize PR handling.

---

## Sync-state labels
- `sync:stale-source`
- `sync:stale-docs`
- `sync:stale-context`

Use for drift visibility and follow-up.

---

## Label Application Rules

### Required on every PR
At minimum, every PR should have:
- one `repo:*` label
- one `change:*` label

### Required when downstream impact exists
Add:
- one or more `impact:*` labels
- matching `review:*` labels when downstream review is required

### Required when automation is involved
Add one of:
- `automation:advisory-only`
- `automation:open-pr`
- `automation:auto-commit-eligible`
- `automation:human-approval-required`

### Recommended default when uncertain
If there is uncertainty, default to:
- `automation:human-approval-required`
- `state:needs-review`

---

## Required Status Checks

Required checks should only be enabled in branch protection after they are actually discoverable in GitHub for the target repo.

## Source repo

### Always required
- `source-ci`

### Recommended required once implemented
- `source-impact-summary`

### Not required by default
- `source-docs-drift-check`
- `source-to-context-sync`

These may run, but should not block ordinary merges by default.

---

## Docs repo

### Always required
- `docs-ci`

### Recommended required once implemented
- `docs-impact-summary`

### Not required by default
- `docs-source-consistency-check`
- `docs-to-context-sync`

These may run, but should not block ordinary merges by default.

---

## Context repo

### Always required
- `context-ci`

### Recommended advisory-to-required progression
- `context-staleness-check` should remain advisory by default

### Not required by default
- `context-generated-refresh`
- `session-close-assist`

These should normally remain PR-opening or manual workflows, not branch-blocking checks.

---

## Sensitive Change Requirement

For PRs touching any of the following in the context repo, human review is mandatory even if CI passes:

- `SYSTEM/**`
- `.github/workflows/**`
- metadata/lifecycle control docs
- automation policy docs
- workflow manifests
- approval rules
- label/check/protection specs

For those PRs, apply:
- `change:policy` or other precise `change:*` label
- `automation:human-approval-required`
- `state:needs-review`

---

## Branch Protection Recommendations

Apply to the default branch of all three repos.

### Required settings
- require pull request before merging
- require approval before merging
- require conversation resolution before merging
- require status checks before merging
- require branch to be up to date before merging
- block force pushes
- block branch deletion

### Strongly recommended settings
- dismiss stale approvals when new commits are pushed
- require review from code owners or designated owner for sensitive paths
- use squash merge by default
- disable direct pushes to protected branches unless there is a very narrow administrative reason

### Optional hardening
- require signed commits if practical
- enforce linear history if it fits your preferred workflow

---

## Path Sensitivity Policy

The following paths should always be treated as sensitive.

## All repos
- `.github/workflows/**`

## Source repo
- source code affecting runtime behavior
- migrations
- auth/security paths
- deployment/infrastructure config
- canonical contracts/specs

## Docs repo
- canonical publishing config
- normative/policy-like public docs
- docs IA or nav control files
- workflow docs that govern system operation

## Context repo
- `SYSTEM/**`
- policy-bearing continuity docs
- metadata/lifecycle standards
- handoff/control docs that alter operating behavior

Sensitive-path PRs must not be auto-merged by default.

---

## Merge Policy

### Recommended merge mode
Use **squash merge** by default for ordinary work.

This keeps history readable while still preserving PR review context.

### Auto-merge policy
Auto-merge should be disabled by default for:
- workflow files
- policy-bearing files
- source implementation files
- canonical docs files
- context control files

Auto-merge may later be enabled only for:
- explicitly allowlisted generated PRs
- PRs labeled `change:generated`
- PRs labeled `automation:auto-commit-eligible`
- PRs that do not touch approval-gated paths
- PRs whose required checks all pass

### Manual merge required
Manual merge should remain required for:
- workflow changes
- branch protection or label-policy changes
- source implementation behavior changes
- docs canon changes with public or normative significance
- context control document changes

---

## Review Policy

### Baseline review rule
One deliberate human review is the minimum for all canonical PRs.

### Stronger review rule for sensitive changes
Require explicit review for:
- any workflow YAML
- branch protection or label-policy changes
- canonical source/runtime changes
- canonical published-doc semantic changes
- `SYSTEM/*` control documents in the context repo

### Solo-first interpretation
Because this project is presently solo-first, the correct operating posture is:

- do not simulate fake team ceremony
- do preserve conscious review for approval-gated areas
- do treat “human approval required” as a deliberate self-review step where you inspect the PR before merging

That means:
- open a PR
- let checks run
- inspect the diff
- verify labels, impacts, and path sensitivity
- then merge consciously

---

## Initial Label-to-Policy Mapping

### `change:workflow`
Implies:
- sensitive path handling
- no auto-merge by default
- human approval required

### `change:policy`
Implies:
- context review required when in context repo
- no auto-merge by default
- deliberate review mandatory

### `change:generated`
Implies:
- candidate for automation-friendly handling
- still blocked from auto-merge if sensitive paths are touched

### `automation:auto-commit-eligible`
Implies:
- only valid for allowlisted generated artifacts
- not valid for workflow or policy paths

### `review:context-required`
Implies:
- do not merge until the continuity/control implications have been checked

---

## Minimal Protection Rollout Order

1. Create labels in all three repos.
2. Apply workflow files.
3. Open test PRs so GitHub discovers the checks.
4. Verify actual check names.
5. Enable required checks in branch protection.
6. Add stricter review expectations for sensitive paths.
7. Only then consider limited auto-merge or auto-commit for generated files.

Do not configure required checks before they exist and run.

---

## Failure Modes to Avoid

Avoid all of the following:

- requiring nonexistent status checks
- assuming drafted workflows are active
- using labels inconsistently across repos
- allowing automation behavior labels on non-allowlisted sensitive changes
- enabling auto-merge on workflow or control-document PRs
- treating passing CI as sufficient approval for policy-bearing changes

---

## Canonical Rule

If there is conflict between informal GitHub practice and this document, this document governs GitHub operational policy for the three-repo system until superseded by an approved replacement.