---
id: system-document-lifecycle-and-versioning-policy
title: Document Lifecycle and Versioning Policy
doc_type: system_policy
status: draft
version: 1.0.0
repo_owner: context
authority_scope: cross-repo-document-lifecycle-and-versioning
canonical: true
generated: false
llm_authored: true
human_approval_required: true
change_control: approval-gated
supersedes: null
superseded_by: null
last_reviewed: 2026-04-05
related_files:
  - SYSTEM/DOCUMENT_METADATA_STANDARD.md
  - SYSTEM/AUTOMATION_BLUEPRINT.md
  - SYSTEM/WORKFLOW_MANIFEST.md
  - SYSTEM/GITHUB_OPERATIONS_SPEC.md
  - SYSTEM/WORKFLOW_APPLY_AND_VERIFY_CHECKLIST.md
---
# Document Lifecycle and Versioning Policy

## Purpose

This document defines the canonical lifecycle and versioning policy for Markdown documents in the three-repo, LLM-first operating system.

It establishes:

- which documents have lifecycle states
- which documents require semantic document versioning
- which documents should rely only on git history plus metadata
- how supersession should work
- how approval status relates to lifecycle state
- how lifecycle policy interacts with repo authority boundaries

This is a control policy document.

---

## Objectives

The policy must make it easy to answer all of the following questions:

- Is this document still current?
- Is this document authoritative?
- Is it only a draft?
- Has it been approved?
- Has it been superseded?
- Should it be used by humans and LLMs as active guidance?
- Does it need semantic document versioning or is git history enough?

The policy must also reduce these common failure modes:

- stale documents being mistaken for active guidance
- draft documents being mistaken for approved documents
- superseded docs remaining in active retrieval paths
- continuity files being treated like immutable specifications
- needless semantic versioning on transient files

---

## Scope

This policy applies primarily to Markdown documents across:

- context repo
- docs repo
- Markdown specs and operating docs in the source repo

This policy does not require semantic document versioning for:

- source code files
- tests
- ordinary scripts
- workflow YAML files
- lockfiles
- most generated artifacts
- binary assets

Those file classes should rely on git history, review policy, and other mechanisms.

---

## Core Principles

### 1. Git history is necessary but not sufficient

Git already gives:

- diff history
- commit history
- authorship history
- branch/PR history

But git alone is often not enough for quick human or machine interpretation.

A document may need explicit lifecycle state and, for some classes, semantic document versioning.

### 2. Lifecycle state matters more than raw timestamps

A recently edited draft may still be less authoritative than an older approved document.

Machines and humans need explicit lifecycle state, not only “last modified.”

### 3. Not all documents need semantic versions

Semantic document versioning should be reserved for documents whose identity and change meaning are important enough to justify it.

### 4. Supersession is better than ambiguity

When an important document is replaced, mark it clearly as superseded rather than leaving two competing “active” documents floating around.

### 5. Policy-bearing docs require stronger governance

Control documents, policy docs, and authority-defining specs require clearer lifecycle signaling and stronger version discipline than transient working-state files.

---

## Lifecycle State Model

This policy defines a controlled document lifecycle vocabulary.

### Core lifecycle states

#### `draft`
The document exists as a working draft and is not yet approved as canonical guidance.

Use when:
- content is still being written or reconciled
- open review questions remain
- the document should not yet be treated as settled operating truth

#### `proposed`
The document is sufficiently formed for formal review and likely intended to replace or establish a canonical standard, but is not yet accepted.

Use when:
- the document is review-ready
- approval is pending
- it may soon become authoritative

#### `approved`
The document’s content has been deliberately accepted.

Use when:
- the content is accepted
- it is authoritative for its scope
- it may now govern behavior or interpretation

For some documents, `approved` is enough on its own. For others, `active` is the more useful steady-state label after approval.

#### `active`
The document is the currently operative version for its scope.

Use when:
- the document is not only approved, but is also the one that should currently be used

Typical for:
- active standards
- active policies
- active manifests
- active runbooks
- active published reference docs

#### `superseded`
The document was once authoritative or relevant, but has been replaced by a newer document.

Use when:
- another document now governs the same scope
- the old document should remain historically visible but not actively used

#### `deprecated`
The document is being phased out or discouraged but may not yet have a direct replacement.

Use when:
- use is discouraged
- removal or retirement is expected
- it may still be referenced temporarily

#### `archived`
The document is historical and retained mainly for recordkeeping.

Use when:
- it is no longer part of active guidance
- it is preserved for history, audit, or context

---

## Continuity-oriented states

Some continuity files are better described with continuity-specific states.

#### `current`
Use for active working-state documents intended to reflect the present situation.

Examples:
- current priorities
- active work
- blockers
- next actions

#### `stale`
Use when a continuity document is known or suspected to lag reality enough that readers should not trust it without review.

#### `historical`
Use for session records, closed handoff notes, and preserved continuity artifacts that are not intended to represent current state.

---

## State Usage Rules

### Control and policy docs
Preferred states:
- `draft`
- `proposed`
- `approved`
- `active`
- `superseded`
- `deprecated`
- `archived`

### Working-state continuity docs
Preferred states:
- `draft`
- `current`
- `stale`
- `historical`

### Generated sync/report docs
Preferred states:
- `draft`
- `current`
- `stale`
- `historical`
- `archived`

### Published docs pages
Preferred states:
- `draft`
- `approved`
- `active`
- `superseded`
- `deprecated`
- `archived`

Do not use lifecycle values casually or interchangeably.

---

## Semantic Document Versioning Policy

## Documents that must have semantic document versions

Semantic document versioning is required for canonical Markdown documents that are any of the following:

- control documents
- policy documents
- standards
- manifests
- blueprints
- invariant documents
- architecture-defining summaries or specs
- documents that are frequently cross-referenced as canonical operating truth

Examples:
- `SYSTEM/AUTOMATION_BLUEPRINT.md`
- `SYSTEM/WORKFLOW_MANIFEST.md`
- `SYSTEM/DOCUMENT_METADATA_STANDARD.md`
- `SYSTEM/DOCUMENT_LIFECYCLE_AND_VERSIONING_POLICY.md`
- major architecture summary/spec docs
- key invariant docs

These documents should include a `version` field in frontmatter.

---

## Documents that normally should not have semantic document versions

These should usually rely on git history and metadata instead:

- current priorities
- active work
- blockers
- next actions
- recent changes
- sync status files
- drift reports
- indexes
- session records
- transient planning notes
- generated summaries

These still need lifecycle metadata, but usually do not need semantic versions.

---

## Optional semantic versioning cases

Some docs may optionally use semantic document versions if they become important enough, such as:

- externally referenced reference docs
- major stable tutorials
- high-value runbooks
- formal implementation plans used as contractual execution guides

Do not promote too many documents into versioned policy-bearing status too early.

---

## Version Numbering Rules

Use `MAJOR.MINOR.PATCH`.

### Increment `MAJOR` when
- the document’s meaning, scope, or governing policy changes materially
- approval or operating rules substantially change
- the document redefines control boundaries or interpretation expectations

### Increment `MINOR` when
- meaningful new content, sections, or clarifications are added
- the document becomes more complete without changing its fundamental scope
- controlled vocabulary or required procedures are expanded compatibly

### Increment `PATCH` when
- wording is clarified
- examples are improved
- typos are fixed
- formatting is improved
- small corrections are made without materially changing policy or scope

This is document semantic versioning, not software release versioning.

---

## Relationship Between Lifecycle and Version

Lifecycle state and version are separate.

Examples:

- a document may be `draft` at version `0.3.0`
- a document may be `approved` at version `1.0.0`
- a document may be `active` at version `1.2.1`
- a document may be `superseded` at version `1.4.0`

### Recommended interpretation

- version explains change progression
- lifecycle explains current authority and usage

Both are needed for important canonical docs.

---

## Supersession Rules

Supersession must be explicit for important documents.

### When to mark a document as superseded
Mark a document `superseded` when:
- a new document takes over the same authority scope
- an old control document is replaced by a revised canonical version under a new identity
- a migration to a new standard or policy is complete enough that the old doc should no longer guide action

### How to express supersession
Use:
- `status: superseded`
- `superseded_by: <id or path>`
- in the replacing doc, use `supersedes: <id or path>`

### Supersession rule
Important documents should not be left in a state where two different files appear equally active for the same authority scope unless that overlap is intentional and documented.

---

## Approval and Lifecycle Rules

### Draft is not accepted
A document with `status: draft` must not be treated as settled operating truth merely because it exists in a repo or chat.

### Proposed is review-ready, not active
A document with `status: proposed` is ready for deliberate review but is still not active authority.

### Approved means accepted
A document with `status: approved` has been consciously accepted.

### Active means presently operative
A document with `status: active` is the one that should currently guide action for its scope.

### Superseded and deprecated are not active guidance
They remain useful for history and audit, but should not be favored in retrieval as active operating truth.

---

## Canonical Status by Repository Role

## Source repo
Lifecycle should primarily distinguish:
- draft implementation plans/specs
- approved architecture or operational docs
- superseded technical guidance

Do not confuse Markdown lifecycle policy with source code release state.

---

## Docs repo
Lifecycle should help distinguish:
- draft pages
- approved/active pages
- deprecated or superseded guidance
- archived historical pages

This is especially useful where old explanatory material may otherwise mislead readers.

---

## Context repo
Lifecycle discipline is especially important here because this repo is the continuity operating layer.

### Particular priorities
- current vs stale working-state docs
- approved vs draft control docs
- superseded vs active operating rules
- historical session records vs current handoff material

---

## Retrieval and Ranking Implications

Future retrieval, indexing, or LLM context assembly should prefer documents in roughly this order, all else equal:

1. `active`
2. `approved`
3. `current`
4. `proposed`
5. `draft`
6. `stale`
7. `deprecated`
8. `superseded`
9. `historical`
10. `archived`

This is a recommendation, not an absolute rule, but it is the right default.

---

## Change Governance by Document Class

## Class 1 — Canonical control and policy docs
Examples:
- standards
- manifests
- blueprints
- lifecycle policies
- metadata standards

### Requirements
- semantic version required
- explicit lifecycle required
- explicit review required
- supersession must be explicit

---

## Class 2 — Architecture/spec/runbook docs
Examples:
- architecture summaries
- design specs
- runbooks
- formal implementation plans

### Requirements
- lifecycle required
- semantic version often required if the doc is canonical and heavily referenced
- supersession should be explicit when replaced

---

## Class 3 — Working-state continuity docs
Examples:
- current priorities
- active work
- blockers
- next actions
- handoff packet

### Requirements
- lifecycle required
- semantic version usually not required
- replacement may be implicit through refresh, unless archival practice calls for explicit handoff succession

---

## Class 4 — Generated sync/report docs
Examples:
- sync status
- recent changes
- drift reports
- indexes

### Requirements
- lifecycle required
- semantic version usually not required
- supersession usually unnecessary because these are refreshed or regenerated

---

## State Transition Guidance

The following are recommended normal transitions.

### Control and policy docs
- `draft` -> `proposed` -> `approved` -> `active`
- `active` -> `superseded`
- `active` -> `deprecated` -> `archived`

### Working-state continuity docs
- `draft` -> `current`
- `current` -> `stale`
- `stale` -> `current`
- `current` -> `historical`

### Generated sync/report docs
- `draft` -> `current`
- `current` -> `stale`
- `stale` -> `current`
- `current` -> `archived`

---

## Anti-Patterns

Avoid the following:

### Versioning everything
Do not assign semantic versions to every note, session, and generated report.

### Treating last modified as status
A recently edited stale file can still be stale.

### Leaving replaced control docs marked active
If a new control doc replaces an old one, mark the old one accordingly.

### Using draft documents as silent operating law
Draft is draft.

### Using lifecycle terms inconsistently
Do not let `approved`, `active`, `current`, and `historical` collapse into vague synonyms.

---

## Practical Rules for This Project

### Immediately adopt
- semantic versioning for new canonical control docs in `SYSTEM/`
- lifecycle metadata for new context repo Markdown docs
- lifecycle metadata for new canonical docs repo pages
- lifecycle metadata for new source repo Markdown specs/ADRs/runbooks

### Gradually retrofit
- existing context control docs
- existing major architecture summaries
- important published docs
- important source repo Markdown engineering docs

### Do not require immediately
- semantic versioning for all current-state files
- semantic versioning for sync reports
- semantic versioning for session records
- lifecycle retrofits for every historical note before the system is in place

---

## Approval Triggers for Version Changes

For canonical control docs:

### PATCH
May often be bundled into ordinary review of the document change.

### MINOR
Should receive conscious review because the document meaning has grown or evolved.

### MAJOR
Should always receive deliberate review because the document’s operating significance changed materially.

Major version increments should not happen casually.

---

## Examples

## Example 1 — New control standard
A new metadata standard is drafted.

Initial frontmatter:
- `status: draft`
- `version: 0.1.0`

After review:
- `status: proposed`
- `version: 0.9.0`

After acceptance:
- `status: approved`
- `version: 1.0.0`

Once in force:
- `status: active`
- `version: 1.0.0`

---

## Example 2 — Clarifying an active control doc
An already active workflow manifest receives clarifying examples and small wording fixes.

Change:
- `version: 1.0.0` -> `1.0.1`
- `status: active` remains unchanged

---

## Example 3 — Expanding an active control doc
A lifecycle policy gains new compatible rules for optional versioning cases.

Change:
- `version: 1.0.1` -> `1.1.0`
- `status: active` remains unchanged

---

## Example 4 — Replacing a control doc
An older operating policy is replaced by a restructured new standard.

Old doc:
- `status: superseded`
- `superseded_by: system-new-policy`

New doc:
- `status: active`
- `version: 1.0.0`
- `supersedes: system-old-policy`

---

## Example 5 — Current-state continuity file
`CURRENT/NEXT_ACTIONS.md` is refreshed repeatedly.

Metadata might be:
- `status: current`
- no semantic `version`
- updated `last_reviewed`

If it falls behind:
- `status: stale`

If preserved after a handoff cycle:
- `status: historical`

---

## Enforcement Philosophy

Enforcement should be introduced in stages.

Recommended order:

1. define lifecycle and versioning policy
2. apply it to new canonical docs first
3. retrofit the most important existing docs
4. add validation checks
5. tighten CI only after adoption is materially underway

Do not weaponize a brand-new governance system against the repo before the repo has had a fair chance to adopt it.

---

## Canonical Rule

If there is conflict between casual document practice and this policy, this document governs lifecycle and semantic document versioning for Markdown documents until superseded by an approved replacement.