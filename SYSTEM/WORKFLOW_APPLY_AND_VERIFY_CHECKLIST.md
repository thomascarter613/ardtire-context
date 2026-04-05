---
id: system-workflow-apply-and-verify-checklist
title: Workflow Apply and Verify Checklist
doc_type: system_spec
status: draft
version: 1.0.0
repo_owner: context
authority_scope: cross-repo-workflow-promotion-and-verification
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
  - SYSTEM/GITHUB_OPERATIONS_SPEC.md
  - SYSTEM/DOCUMENT_METADATA_STANDARD.md
  - SYSTEM/DOCUMENT_LIFECYCLE_AND_VERSIONING_POLICY.md
---
# Workflow Apply and Verify Checklist

## Purpose

This checklist is the canonical operating procedure for moving workflow files from drafted state into verified repository state.

It exists to prevent a workflow from being mistaken as real merely because it was written in chat or described in a control document.

This checklist covers:

- reconciliation
- local application
- local verification
- commit verification
- push verification
- GitHub discovery verification
- required-check wiring
- post-apply documentation updates

---

## Core Rule

For every workflow file, verify these states separately:

- drafted in chat
- applied locally
- committed locally
- pushed
- active on GitHub

Never collapse those states into one.

---

## Current Canonical Drafted Workflow Set

## Source repo
- `.github/workflows/source-ci.yml`
- `.github/workflows/source-impact-summary.yml`
- `.github/workflows/source-docs-drift-check.yml`
- `.github/workflows/source-to-context-sync.yml`

## Docs repo
- `.github/workflows/docs-ci.yml`
- `.github/workflows/docs-impact-summary.yml`
- `.github/workflows/docs-source-consistency-check.yml`
- `.github/workflows/docs-to-context-sync.yml`

## Context repo
- `.github/workflows/context-ci.yml`
- `.github/workflows/context-generated-refresh.yml`
- `.github/workflows/context-staleness-check.yml`
- `.github/workflows/session-close-assist.yml`

These are the twelve currently intended top-level repo workflows described by the manifest and blueprint.

---

## Phase 0 — Reconciliation Before Application

### 0.1 Build the workflow ledger

Create a ledger with these columns:

- workflow name
- owning repo
- target path
- drafted YAML accepted? yes/no
- applied locally? yes/no
- committed locally? yes/no
- pushed? yes/no
- active on GitHub? yes/no
- check name observed
- notes
- last verified date

### 0.2 Reconcile file names exactly

Verify that the workflow names in the ledger match the workflow manifest exactly.

Do not silently rename files during application.

### 0.3 Separate intended from proven state

Before applying anything, explicitly mark which workflows are:
- only drafted
- already applied locally
- already committed
- already pushed
- already active on GitHub

If a state is unknown, record it as unknown rather than assuming it.

---

## Phase 1 — Preflight for All Repos

### 1.1 Use a dedicated branch per repo

For each repo:
- create or switch to a workflow-promotion branch
- do not work directly on the protected default branch

### 1.2 Confirm workflow directory exists

Ensure this path exists in each repo:
- `.github/workflows/`

### 1.3 Confirm required scripts/actions exist

Before adding a workflow, verify that any local scripts, actions, or referenced paths in that YAML actually exist or are intentionally still to-be-created.

Do not push broken references knowingly unless the explicit goal is to scaffold a future placeholder and you are marking it as such.

---

## Phase 2 — Apply Source Repo Workflows

Apply these files if the accepted YAML bodies exist:

- `.github/workflows/source-ci.yml`
- `.github/workflows/source-impact-summary.yml`
- `.github/workflows/source-docs-drift-check.yml`
- `.github/workflows/source-to-context-sync.yml`

### For each source workflow
1. create or update the target file
2. paste the accepted YAML body
3. save
4. run `git diff -- <path>`
5. run `git status --short`
6. validate syntax with available tooling such as `actionlint`
7. verify referenced actions, scripts, secrets, and paths
8. record `applied locally = yes` only after the file truly exists in the working tree

### Source repo local verification
After all source workflows are applied:
- list `.github/workflows/`
- confirm all four expected names are present
- confirm no stale or alternate naming remains
- inspect each workflow `name:` field for stability and clarity

---

## Phase 3 — Apply Docs Repo Workflows

Apply these files if the accepted YAML bodies exist:

- `.github/workflows/docs-ci.yml`
- `.github/workflows/docs-impact-summary.yml`
- `.github/workflows/docs-source-consistency-check.yml`
- `.github/workflows/docs-to-context-sync.yml`

### For each docs workflow
1. create or update the target file
2. paste the accepted YAML body
3. save
4. run `git diff -- <path>`
5. run `git status --short`
6. validate syntax
7. verify referenced actions, scripts, config paths, and artifacts
8. record `applied locally = yes` only after the file truly exists in the working tree

### Docs repo local verification
After all docs workflows are applied:
- list `.github/workflows/`
- confirm all four expected names are present
- confirm no stale or alternate naming remains
- inspect each workflow `name:` field for stability and clarity

---

## Phase 4 — Apply Context Repo Workflows

Apply these files if the accepted YAML bodies exist:

- `.github/workflows/context-ci.yml`
- `.github/workflows/context-generated-refresh.yml`
- `.github/workflows/context-staleness-check.yml`
- `.github/workflows/session-close-assist.yml`

### For each context workflow
1. create or update the target file
2. paste the accepted YAML body
3. save
4. run `git diff -- <path>`
5. run `git status --short`
6. validate syntax
7. verify referenced actions, scripts, templates, and paths
8. verify mutation-capable workflows do not target forbidden files or forbidden repos
9. record `applied locally = yes` only after the file truly exists in the working tree

### Context repo local verification
After all context workflows are applied:
- list `.github/workflows/`
- confirm all four expected names are present
- confirm no stale or alternate naming remains
- inspect each workflow `name:` field for stability and clarity
- confirm `context-generated-refresh.yml` and `session-close-assist.yml` still respect approval boundaries

---

## Phase 5 — Local Commit Verification

For each repo separately:

### 5.1 Review the diff deliberately
- inspect all workflow YAML diffs manually
- verify no unintended files changed
- verify no secrets, tokens, or placeholders were introduced
- verify no workflow exceeds repo authority boundaries

### 5.2 Commit intentionally
Use commit messages that make the state explicit, for example:
- `chore(github): apply drafted source workflows`
- `chore(github): apply drafted docs workflows`
- `chore(github): apply drafted context workflows`

### 5.3 Update the ledger
Only after the commit exists:
- set `committed locally = yes`
- record commit hash

---

## Phase 6 — Push and PR Verification

For each repo separately:

### 6.1 Push the branch
Push the workflow-promotion branch to the remote.

### 6.2 Open a PR
Open one PR per repo.

Do not mentally bundle three repos into one untracked promotion event.

### 6.3 Apply labels
At minimum:
- one `repo:*` label
- one `change:*` label
- one `automation:*` label

Add `impact:*` and `review:*` labels where appropriate.

### 6.4 Update the ledger
Only after push:
- set `pushed = yes`
- record PR link

---

## Phase 7 — GitHub Discovery Verification

For each repo separately:

### 7.1 Confirm workflow discovery
In GitHub Actions, verify each new workflow appears in the repo’s workflow list.

### 7.2 Confirm trigger registration
Verify the workflow is registered for the triggers it declares:
- `pull_request`
- `push`
- `schedule`
- `workflow_dispatch`
- `workflow_run`
- `repository_dispatch`

as applicable

### 7.3 Confirm first run
Verify at least one real run occurred where appropriate.

For manual or scheduled workflows, verify they are recognized and runnable even if they have not yet done meaningful work.

### 7.4 Update the ledger
Only after discovery:
- set `active on GitHub = yes`
- record the observed check/workflow name

---

## Phase 8 — Branch Protection and Required Check Wiring

Do this only after the workflows have been discovered successfully.

### 8.1 Source repo
Verify actual check names for:
- `source-ci`
- optionally `source-impact-summary`

### 8.2 Docs repo
Verify actual check names for:
- `docs-ci`
- optionally `docs-impact-summary`

### 8.3 Context repo
Verify actual check names for:
- `context-ci`

Keep:
- `context-generated-refresh`
- `context-staleness-check`
- `session-close-assist`

non-required by default unless policy changes later.

### 8.4 Then enable required checks
Only after observed check names are confirmed, wire them into branch protection.

Do not require checks that GitHub does not yet know about.

---

## Phase 9 — Functional Behavior Verification

### 9.1 Validation workflows
Open a harmless PR in each repo and verify:
- CI runs
- pass/fail behavior is correct
- blocking behavior matches policy

### 9.2 Summary/analysis workflows
Verify:
- summaries and reports are produced
- outputs are in the expected paths or artifacts
- summaries do not mutate canonical truth unexpectedly

### 9.3 Drift/check workflows
Verify:
- drift or consistency signals are sensible
- they do not silently rewrite downstream canon
- issues or PR suggestions are reviewable

### 9.4 Sync/refresh workflows
Verify:
- updates are limited to allowlisted generated artifacts or PR-based proposals
- they do not directly mutate protected branches in other repos
- they do not touch control documents without review

### 9.5 Session-close workflow
Verify:
- it is manual only
- it produces a reviewable PR or delta
- it does not silently auto-promote interpretive continuity state

---

## Phase 10 — Post-Apply Documentation Update

After each repo’s workflow PR is merged:

1. update the workflow ledger
2. update `SYSTEM/WORKFLOW_MANIFEST.md` if the deployment state changed materially
3. update `SYSTEM/AUTOMATION_BLUEPRINT.md` if actual behavior differs from intended policy
4. update `SYSTEM/GITHUB_OPERATIONS_SPEC.md` if actual check names or protection policy changed
5. keep drafted/applied/committed/pushed/active distinctions explicit

---

## Immediate Stop Conditions

Stop and resolve before proceeding if any of the following occurs:

- a workflow filename differs from the manifest
- a YAML body references nonexistent scripts, actions, or files without that being intentional
- a workflow can rewrite a protected branch in another repo without explicit approved policy
- a generated-refresh workflow can touch control documents
- a check is being configured as required before GitHub has discovered it
- a PR touching workflow/control paths is being treated as auto-merge eligible
- actual behavior conflicts with repo authority boundaries

---

## Completion Definition

This workflow-promotion effort is complete only when:

- every intended workflow has a ledger row
- every applied workflow exists in the correct repo path
- every committed workflow has a commit hash
- every pushed workflow has a PR or remote reference
- every active workflow is actually visible in GitHub Actions
- required checks are wired only after discovery
- no workflow violates repo authority boundaries
- no drafted workflow is being mistaken for deployed reality

---

## Canonical Rule

If there is any conflict between casual workflow promotion practice and this checklist, this checklist governs workflow application and verification until superseded by an approved replacement.