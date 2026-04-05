---
id: system-document-metadata-standard
title: Document Metadata Standard
doc_type: system_standard
status: draft
version: 1.0.0
repo_owner: context
authority_scope: cross-repo-markdown-metadata-standard
canonical: true
generated: false
llm_authored: true
human_approval_required: true
change_control: approval-gated
supersedes: null
superseded_by: null
last_reviewed: 2026-04-05
related_files:
  - SYSTEM/DOCUMENT_LIFECYCLE_AND_VERSIONING_POLICY.md
  - SYSTEM/AUTOMATION_BLUEPRINT.md
  - SYSTEM/WORKFLOW_MANIFEST.md
  - SYSTEM/GITHUB_OPERATIONS_SPEC.md
  - SYSTEM/WORKFLOW_APPLY_AND_VERIFY_CHECKLIST.md
---

# Document Metadata Standard

## Purpose

This document defines the canonical metadata standard for Markdown documents across the three-repo, LLM-first operating system.

It exists to make project documents easier for both humans and machines to interpret correctly.

This standard defines:

- which documents should carry frontmatter
- which documents should not
- the required metadata fields for each document class
- the allowed values and meanings of those fields
- how metadata supports authority boundaries, continuity, retrieval, review, and automation
- how this standard should be adopted going forward

This is a control document. It governs document metadata policy.

---

## Objectives

The metadata system must improve all of the following:

- human readability
- machine readability
- retrieval accuracy
- authority-boundary clarity
- lifecycle clarity
- approval and review signaling
- stale/superseded document detection
- continuity quality across fresh chats

The metadata system must **not** become decorative bureaucracy.

If a field does not help humans, machines, review flow, or authority interpretation, it should not be required.

---

## Scope

This standard applies primarily to **Markdown documents** in:

- the context repo
- the docs repo
- Markdown specification and planning documents in the source repo

This standard does **not** require the same metadata model for:

- source code files
- tests
- scripts
- lockfiles
- binary assets
- most generated machine artifacts
- GitHub workflow YAML files

Those file classes may use other forms of metadata where appropriate, but this standard is focused on Markdown documents.

---

## Core Principles

### 1. Metadata must carry operational meaning

Metadata is not for decoration.

The most important metadata is metadata that helps determine:

- what kind of document this is
- whether it is canonical
- which repo owns its truth
- whether it is authored or generated
- whether it is current, draft, approved, active, or superseded
- whether human approval is required

### 2. Metadata must support authority boundaries

In a three-repo system, machines must be able to distinguish:

- implementation truth
- publishing truth
- continuity truth

Metadata must help prevent these from being confused.

### 3. Not every file deserves the same metadata burden

A canonical operating spec needs more metadata than a transient sync report.

This standard uses **metadata profiles** rather than one oversized schema for every file.

### 4. Metadata should be easy to read in plain text

The frontmatter should remain understandable even when a human opens the file in a terminal or basic editor.

### 5. Metadata should support future automation

This standard should make future validation, filtering, indexing, drift detection, and handoff reconstruction easier.

---

## Frontmatter Format

Use YAML frontmatter at the top of Markdown files.

Example shape:

```yaml
---
id: system-workflow-manifest
title: Workflow Manifest
doc_type: system_spec
status: approved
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
---
```

### Formatting rules

* keys should use `snake_case`
* dates should use `YYYY-MM-DD`
* booleans should use `true` or `false`
* use `null` instead of empty-string placeholders
* lists should be true YAML arrays
* keep field ordering stable where possible
* do not include fields whose meaning is unclear or inconsistent

---

## Metadata Adoption Rules

### Frontmatter is required for

#### Context repo

All non-trivial Markdown files in:

* `SYSTEM/`
* `CURRENT/`
* `SYNC/`
* `TEMPLATES/`
* `BOOTSTRAP_PROMPTS/`

Session records under `SESSIONS/` should also use frontmatter.

#### Docs repo

Canonical Markdown docs that are part of the publishing layer, especially:

* reference pages
* explanations
* tutorials
* architecture docs
* policy-like docs
* major navigation or IA control pages

#### Source repo

Markdown files that define planning, architecture, decisions, operations, or formal specifications, especially:

* ADRs
* architecture notes
* implementation plans
* runbooks
* design specs
* release-readiness or technical planning docs

### Frontmatter is not required for

* `.ts`, `.js`, `.py`, `.go`, `.java`, and similar code files
* ordinary tests
* generated lockfiles
* binary assets
* GitHub workflow YAML files
* trivial README fragments or intentionally lightweight notes unless later upgraded into canonical docs

---

## Metadata Profiles

This standard defines four main metadata profiles.

### Profile A — Canonical control and policy documents

Use for:

* standards
* policies
* manifests
* blueprints
* operating specs
* invariants
* cross-repo control documents

Examples:

* `SYSTEM/AUTOMATION_BLUEPRINT.md`
* `SYSTEM/WORKFLOW_MANIFEST.md`
* this document

#### Required fields

* `id`
* `title`
* `doc_type`
* `status`
* `version`
* `repo_owner`
* `authority_scope`
* `canonical`
* `generated`
* `llm_authored`
* `human_approval_required`
* `change_control`
* `supersedes`
* `superseded_by`
* `last_reviewed`

#### Optional fields

* `related_files`
* `reviewers`
* `notes`

---

### Profile B — Working-state continuity documents

Use for:

* handoff packets
* current priorities
* active work
* blockers
* next actions
* open questions
* current phase or current wave state

Examples:

* `CURRENT/HANDOFF_PACKET.md`
* `CURRENT/CURRENT_PRIORITIES.md`
* `CURRENT/ACTIVE_WORK.md`

#### Required fields

* `id`
* `title`
* `doc_type`
* `status`
* `repo_owner`
* `canonical`
* `generated`
* `llm_authored`
* `human_approval_required`
* `refresh_policy`
* `last_reviewed`

#### Optional fields

* `source_inputs`
* `staleness_threshold_days`
* `related_files`
* `supersedes`
* `superseded_by`

---

### Profile C — Generated or semi-generated sync/report documents

Use for:

* sync status files
* change summary files
* drift reports
* indexes
* generated inventories
* recent changes rollups

Examples:

* `SYNC/SOURCE_SYNC_STATUS.md`
* `SYNC/DOCS_SYNC_STATUS.md`
* `CURRENT/RECENT_CHANGES.md`
* `SESSIONS/INDEX.md`

#### Required fields

* `id`
* `title`
* `doc_type`
* `status`
* `repo_owner`
* `canonical`
* `generated`
* `generation_method`
* `human_approval_required`
* `last_reviewed`

#### Optional fields

* `source_inputs`
* `generated_from`
* `related_files`
* `notes`

---

### Profile D — Session and historical records

Use for:

* session records
* handoff archives
* historical summaries
* archival continuity notes

Examples:

* `SESSIONS/2026/session-2026-04-05-01.md`

#### Required fields

* `id`
* `title`
* `doc_type`
* `status`
* `repo_owner`
* `canonical`
* `generated`
* `llm_authored`
* `human_approval_required`
* `session_date`
* `last_reviewed`

#### Optional fields

* `source_inputs`
* `related_files`
* `notes`

---

## Field Definitions

## Universal fields

### `id`

A stable machine-readable identifier for the document.

#### Rules

* lowercase kebab-case
* unique within the repo
* should remain stable across content revisions unless the document identity itself changes

#### Example

`system-document-metadata-standard`

---

### `title`

Human-readable document title.

#### Rules

* should match the visible document title
* should be concise and stable

---

### `doc_type`

The document’s functional class.

#### Recommended values

* `system_standard`
* `system_policy`
* `system_spec`
* `workflow_manifest`
* `automation_blueprint`
* `architecture_summary`
* `domain_summary`
* `implementation_plan`
* `runbook`
* `adr`
* `current_state`
* `handoff`
* `sync_report`
* `drift_report`
* `index`
* `session_record`
* `reference`
* `tutorial`
* `explanation`

The allowed vocabulary may grow over time, but it should remain controlled.

---

### `status`

The document lifecycle state.

Common values are defined in the lifecycle policy document and include:

* `draft`
* `proposed`
* `approved`
* `active`
* `superseded`
* `deprecated`
* `archived`
* `current`
* `stale`
* `historical`

Not every value applies to every profile.

---

### `repo_owner`

Which repository canonically owns this document.

Allowed values:

* `source`
* `docs`
* `context`

This is about canonical ownership, not where a derivative copy might appear.

---

### `canonical`

Whether this file is itself a canonical source for its truth class.

Allowed values:

* `true`
* `false`

Examples:

* `SYSTEM/AUTOMATION_BLUEPRINT.md` in the context repo: `true`
* a generated drift summary copied from another source: usually `false`

---

### `generated`

Whether the file is primarily machine-generated or machine-refreshed.

Allowed values:

* `true`
* `false`

This does not mean “contains no human judgment.” It means the file is primarily generated/refreshed by automation.

---

### `llm_authored`

Whether the file’s primary authored content is expected to come from the LLM.

Allowed values:

* `true`
* `false`

Examples:

* handoff packet: usually `true`
* generated sync ledger: often `false`
* an LLM-drafted architecture summary: usually `true`

---

### `human_approval_required`

Whether changes to this file class require explicit human approval before canonical acceptance.

Allowed values:

* `true`
* `false`

This is about merge/acceptance policy, not whether a human may read it.

---

### `last_reviewed`

The last date on which the document was consciously reviewed.

Format:

* `YYYY-MM-DD`

This is not always the same as last modified date.

---

## Control and policy fields

### `version`

Semantic document version.

Use only where the lifecycle/versioning policy says semantic document versioning is required.

Typical example:
`1.0.0`

---

### `authority_scope`

A concise description of the truth boundary this document governs or represents.

Examples:

* `cross-repo-workflow-inventory`
* `cross-repo-markdown-metadata-standard`
* `source-implementation-architecture-summary`
* `docs-publishing-ia`

This field is especially important for canonical control and summary docs.

---

### `change_control`

How changes to the document should be governed.

Recommended values:

* `approval-gated`
* `pr-required`
* `generated-pr`
* `auto-commit-eligible`
* `manual-update`

This field should reflect actual governance policy, not aspiration.

---

### `supersedes`

Document identifier or path this file supersedes.

Use `null` if not applicable.

---

### `superseded_by`

Document identifier or path that supersedes this file.

Use `null` if not applicable.

---

## Continuity and generated-document fields

### `refresh_policy`

How the document is expected to be refreshed.

Recommended values:

* `manual`
* `llm-assisted`
* `generated`
* `generated-with-review`
* `session-close`
* `scheduled-refresh`

---

### `generation_method`

How a generated or semi-generated file is produced.

Recommended values:

* `deterministic`
* `semi-deterministic`
* `llm-assisted`
* `manual-assembly`

---

### `source_inputs`

A list of major upstream inputs used to produce or maintain the file.

Example:

```yaml
source_inputs:
  - source repo impact summaries
  - docs repo impact summaries
  - current repo state
```

---

### `generated_from`

More specific upstream files, workflows, or data sources used for generation.

This is optional and most useful for generated sync/report docs.

---

## Historical/session fields

### `session_date`

Date of the represented session or handoff record.

Format:

* `YYYY-MM-DD`

---

## Relationship fields

### `related_files`

List of closely related canonical documents.

Use this to aid human navigation and machine retrieval.

---

### `reviewers`

Optional list of expected reviewer roles or named maintainers where helpful.

This is optional because solo operation should not be forced into fake team metadata.

---

### `notes`

Optional free-form notes for exceptional cases.

Do not use this field as a junk drawer.

---

## Required Field Matrix

| Field                     | Profile A | Profile B | Profile C | Profile D |
| ------------------------- | --------- | --------- | --------- | --------- |
| `id`                      | required  | required  | required  | required  |
| `title`                   | required  | required  | required  | required  |
| `doc_type`                | required  | required  | required  | required  |
| `status`                  | required  | required  | required  | required  |
| `version`                 | required  | no        | no        | no        |
| `repo_owner`              | required  | required  | required  | required  |
| `authority_scope`         | required  | no        | no        | no        |
| `canonical`               | required  | required  | required  | required  |
| `generated`               | required  | required  | required  | required  |
| `llm_authored`            | required  | required  | no        | optional  |
| `human_approval_required` | required  | required  | required  | required  |
| `change_control`          | required  | no        | no        | no        |
| `refresh_policy`          | no        | required  | no        | no        |
| `generation_method`       | no        | no        | required  | no        |
| `session_date`            | no        | no        | no        | required  |
| `supersedes`              | required  | optional  | no        | optional  |
| `superseded_by`           | required  | optional  | no        | optional  |
| `last_reviewed`           | required  | required  | required  | required  |

---

## Repository-Specific Guidance

## Context repo

This repo should have the strongest metadata discipline because it is the continuity operating layer.

### Required approach

* use frontmatter broadly
* keep metadata consistent
* ensure canonical control docs have semantic document versions
* ensure working-state docs clearly signal whether they are generated, LLM-authored, or manually maintained

### Special priority fields

* `repo_owner`
* `canonical`
* `generated`
* `llm_authored`
* `human_approval_required`
* `refresh_policy`
* `status`

---

## Docs repo

This repo should use frontmatter for canonical docs pages and important structural documents.

### Priorities

* publishing truth
* reader intent
* stable retrieval
* page type clarity
* lifecycle clarity for normative pages

This repo may choose to expose some metadata in site builds later, but that is not required for this standard.

---

## Source repo

Use frontmatter for Markdown documents that define engineering intent or control, not for ordinary code files.

### Priorities

* ADRs
* architecture notes
* implementation plans
* technical specs
* runbooks
* operational notes that affect implementation truth

---


# Controlled Vocabulary

# Controlled `doc_type` Vocabulary

**Completion countdown:** 1 small standards pass after this, if you want me to do the controlled `status` vocabulary the same way.

Use this as the canonical `doc_type` set for the context repo and, where appropriate, the other two repos.

## Core control and system docs

```yaml
system_standard
system_policy
system_spec
workflow_manifest
automation_blueprint
architecture_summary
system_invariants
system_context
```

## Working-state continuity docs

```yaml
current_state
handoff
```

## Generated continuity and sync docs

```yaml
sync_report
drift_report
index
```

## Historical/session docs

```yaml
session_record
```

## Operational prompt/template docs

```yaml
bootstrap_prompt
template
```

## Docs-repo content types

```yaml
reference
tutorial
explanation
how_to
```

## Source-repo engineering doc types

```yaml
adr
implementation_plan
runbook
design_spec
technical_note
release_note
```

---

# Recommended meanings

## `system_standard`

Use for standards that define how something should be structured or written.

Examples:

* metadata standards
* naming standards
* formatting standards

## `system_policy`

Use for rules that govern behavior, lifecycle, approval, or control.

Examples:

* lifecycle/versioning policy
* approval policy
* review policy

## `system_spec`

Use for formal operational specs that define how a system process should work.

Examples:

* GitHub operations spec
* workflow apply/verify checklist

## `workflow_manifest`

Use only for the canonical workflow inventory/build sheet.

## `automation_blueprint`

Use only for the canonical automation operating model.

## `architecture_summary`

Use for high-level architecture truth intended to orient humans and LLMs.

## `system_invariants`

Use for non-negotiable rules and boundaries.

## `system_context`

Use for broad project/system context documents.

---

## `current_state`

Use for current continuity documents such as:

* current phase
* current priorities
* active work
* next actions
* blockers
* open questions

## `handoff`

Use for handoff packets and handoff archive records.

---

## `sync_report`

Use for generated or semi-generated sync/status documents.

Examples:

* source sync status
* docs sync status
* automation run status
* context staleness status

## `drift_report`

Use for files specifically about detected drift or mismatch.

## `index`

Use for generated navigational/index files.

Examples:

* sessions index
* decision log index

---

## `session_record`

Use for individual historical session files.

---

## `bootstrap_prompt`

Use for prompts intended to reconstruct context in a new chat.

## `template`

Use for reusable document templates.

---

## `reference`

Use for factual lookup-style docs pages.

## `tutorial`

Use for step-by-step teaching docs.

## `explanation`

Use for conceptual understanding docs.

## `how_to`

Use for task-oriented procedural docs that are not full tutorials.

---

## `adr`

Use for architecture decision records.

## `implementation_plan`

Use for execution plans tied to implementation work.

## `runbook`

Use for operational procedures.

## `design_spec`

Use for detailed technical or product design specs.

## `technical_note`

Use for focused engineering notes that are important but not full ADRs/specs.

## `release_note`

Use for release-oriented summaries.

---

# Recommended usage rules

## Be strict about the special-purpose types

These should be used only for their one intended file:

* `workflow_manifest`
* `automation_blueprint`

That prevents ambiguity.

## Prefer the more specific type when it exists

For example:

* use `workflow_manifest`, not `system_spec`
* use `automation_blueprint`, not `system_policy`
* use `session_record`, not `current_state`

## Do not invent ad hoc `doc_type` values casually

If you need a new one later, add it deliberately to the controlled vocabulary rather than improvising file by file.

---

### Allowed `status` Values

The `status` field expresses the document’s lifecycle or present operating state.

Not every value applies to every document class.

#### Core lifecycle values
- `draft`
- `proposed`
- `approved`
- `active`
- `superseded`
- `deprecated`
- `archived`

#### Continuity-oriented values
- `current`
- `stale`
- `historical`

### Meanings

#### `draft`
Working draft. Not yet accepted as canonical guidance.

#### `proposed`
Formed enough for deliberate review, but not yet accepted.

#### `approved`
Consciously accepted as valid.

#### `active`
Currently operative document for its scope.

#### `superseded`
Replaced by a newer document serving the same scope.

#### `deprecated`
Still exists, but its use is discouraged and may be phased out.

#### `archived`
Retained for history or audit, not active use.

#### `current`
Represents present working state and is intended for active use.

#### `stale`
Known or suspected to lag reality enough that it should not be trusted without review.

#### `historical`
Preserved as a past record, not intended to represent current state.

### Recommended usage by document class

#### Control and policy documents
Preferred values:
- `draft`
- `proposed`
- `approved`
- `active`
- `superseded`
- `deprecated`
- `archived`

#### Working-state continuity documents
Preferred values:
- `draft`
- `current`
- `stale`
- `historical`

#### Generated sync and report documents
Preferred values:
- `draft`
- `current`
- `stale`
- `historical`
- `archived`

#### Session records
Preferred values:
- `historical`

### Rules

- Do not use `approved`, `active`, and `current` interchangeably.
- Do not treat `draft` as accepted operating truth.
- Use `superseded` when a document has actually been replaced.
- Prefer `current` for live continuity files such as `CURRENT/*`.
- Prefer `historical` for session records and archived handoff materials.

---

### Allowed `change_control` Values

The `change_control` field expresses how changes to a document should be governed.

It indicates the expected review and promotion path for edits to that file.

#### Allowed values
- `approval-gated`
- `pr-required`
- `generated-pr`
- `auto-commit-eligible`
- `manual-update`

### Meanings

#### `approval-gated`
Changes require explicit human approval before canonical acceptance.

Use for:
- policy documents
- control documents
- workflow manifests
- automation blueprints
- metadata/lifecycle standards
- invariant documents
- other high-impact canonical files

#### `pr-required`
Changes should land through a pull request and deliberate review, but do not necessarily require an elevated approval gate beyond the normal canonical PR process.

Use for:
- important architecture summaries
- significant runbooks
- major planning/spec docs
- canonical docs pages that should be reviewed before merge

#### `generated-pr`
Changes are expected to be proposed by automation or generation flow, but should be reviewed through a pull request before acceptance.

Use for:
- interpretive continuity updates
- generated draft updates to meaningful docs
- session-close proposals
- automation-proposed refreshes of reviewable documents

#### `auto-commit-eligible`
Changes may be auto-committed by automation, but only if the file is explicitly allowlisted by policy and does not touch approval-gated meaning.

Use for:
- low-risk generated indexes
- sync status files
- generated recent-change rollups
- machine-maintained report files

This value indicates eligibility, not unconditional permission.

#### `manual-update`
Changes are expected to be performed manually rather than by automation.

Use for:
- prompts
- templates
- hand-maintained notes
- files where human authorship is the normal operating mode

### Recommended usage by document class

#### Control and policy documents
Preferred values:
- `approval-gated`

#### Canonical architecture/spec/planning docs
Preferred values:
- `pr-required`
- `approval-gated` for especially sensitive files

#### Working-state continuity docs
Preferred values:
- `generated-pr`
- `manual-update`
- occasionally `approval-gated` if the file is especially sensitive

#### Generated sync/report docs
Preferred values:
- `auto-commit-eligible`
- `generated-pr`

#### Prompts and templates
Preferred values:
- `manual-update`

### Rules

- Do not mark a file `auto-commit-eligible` unless policy actually allows that class of file to be machine-updated.
- `auto-commit-eligible` does not override branch protection, sensitive-path rules, or approval-gated policy.
- Prefer `approval-gated` for anything that defines rules, authority, governance, or operating boundaries.
- Prefer `generated-pr` when automation may draft the change but a human should still review it.
- Prefer `manual-update` when automation is not the normal authoring path.

---

### Allowed `refresh_policy` Values

The `refresh_policy` field expresses how a document is normally kept up to date.

It describes the expected maintenance path for documents whose contents may be refreshed over time.

Not every document needs this field. It is most useful for working-state continuity files, prompts, templates, and other documents with an expected refresh mode.

#### Allowed values
- `manual`
- `llm-assisted`
- `generated`
- `generated-with-review`
- `session-close`
- `scheduled-refresh`

### Meanings

#### `manual`
The document is normally updated directly by a human.

Use for:
- hand-maintained prompts
- templates
- manually curated notes
- documents where automation is not the expected maintenance path

#### `llm-assisted`
The document is normally updated with LLM help, but remains human-reviewed or human-driven.

Use for:
- current priorities
- active work
- next actions
- blockers
- open questions
- interpretive continuity summaries

#### `generated`
The document is normally refreshed by automation with little or no human intervention once the workflow is trusted.

Use for:
- low-risk generated indexes
- deterministic sync-status files
- machine-maintained ledgers

#### `generated-with-review`
The document is normally produced or refreshed by automation, but should be reviewed before canonical acceptance.

Use for:
- reviewable generated summaries
- moderate-risk continuity refreshes
- automation-drafted but meaning-bearing documents

#### `session-close`
The document is normally refreshed as part of session-close or handoff capture.

Use for:
- handoff packet
- end-of-session continuity materials
- session-close generated updates

#### `scheduled-refresh`
The document is normally refreshed on a scheduled cadence.

Use for:
- staleness status files
- recurring sync summaries
- periodic generated reports

### Recommended usage by document class

#### Working-state continuity documents
Preferred values:
- `llm-assisted`
- `session-close`

#### Generated sync and report documents
Preferred values:
- `generated`
- `generated-with-review`
- `scheduled-refresh`

#### Prompts and templates
Preferred values:
- `manual`

### Rules

- Do not use `generated` unless the file is actually intended to be maintained by automation.
- Prefer `generated-with-review` over `generated` when the file carries interpretive meaning.
- Prefer `llm-assisted` for human-reviewed continuity files rather than pretending they are fully generated.
- Prefer `session-close` when the primary refresh event is the end of a working session.
- Prefer `manual` for prompts and templates unless you later adopt a formal generation workflow for them.

---

### Allowed `generation_method` Values

The `generation_method` field expresses how a generated or semi-generated document is produced.

It is most useful for generated reports, indexes, sync files, drift files, and other machine-maintained or machine-assisted artifacts.

This field should normally be omitted for documents that are primarily hand-authored.

#### Allowed values
- `deterministic`
- `semi-deterministic`
- `llm-assisted`
- `manual-assembly`

### Meanings

#### `deterministic`
The document is produced by a repeatable process that should generate materially the same result from the same inputs.

Use for:
- sync status files
- indexes
- machine-derived ledgers
- workflow-run summaries
- structured inventories

#### `semi-deterministic`
The document is mostly machine-produced, but may include ordering, heuristics, filtering, or other light interpretation that can vary slightly across runs.

Use for:
- session indexes with ranking or grouping
- repo maps with inferred structure
- verification summaries with prioritization
- generated rollups that include light non-random interpretation

#### `llm-assisted`
The document is generated or refreshed with meaningful LLM involvement.

Use for:
- recent changes summaries
- drift reports
- continuity summaries
- interpretive generated documents
- machine-proposed updates that require reasoning or editorial synthesis

#### `manual-assembly`
The document is assembled by a human from generated inputs, workflow artifacts, or machine-produced materials.

Use for:
- hand-curated summary files based on automation output
- manually compiled rollout or verification summaries
- temporary bootstrap files created before automation is active

### Recommended usage by document class

#### Generated sync and report documents
Preferred values:
- `deterministic`
- `semi-deterministic`
- `llm-assisted`

#### Bootstrap seed files for future automation
Preferred values:
- `manual-assembly`
- later replaced by `deterministic`, `semi-deterministic`, or `llm-assisted` once automation takes over

### Rules

- Do not use `generation_method` for primarily hand-authored canonical control documents.
- Prefer `deterministic` when the file should be reproducible from the same inputs.
- Prefer `semi-deterministic` when the file is mostly machine-produced but includes heuristic shaping.
- Prefer `llm-assisted` when the output depends materially on summarization, interpretation, or synthesis by an LLM.
- Prefer `manual-assembly` for bootstrap seed files created before the intended automation is actually active.
- Do not claim a file is `deterministic` if meaningful editorial judgment is part of the process.


---

### Allowed `repo_owner` Values

The `repo_owner` field expresses which repository canonically owns the document’s truth.

This field is about **canonical ownership**, not about where a copy, derivative, or reference to the document might appear.

#### Allowed values
- `source`
- `docs`
- `context`

### Meanings

#### `source`
The source repository canonically owns this document’s truth.

Use for documents whose primary truth belongs to:
- implementation
- source code behavior
- engineering execution
- contracts/specifications tied to implementation
- migrations
- implementation-facing architecture or operations

Examples:
- ADRs in the source repo
- implementation plans
- technical runbooks tied to source behavior
- source-owned design specs

#### `docs`
The docs repository canonically owns this document’s truth.

Use for documents whose primary truth belongs to:
- published documentation
- reader-facing explanations
- tutorials
- reference content
- docs information architecture
- docs navigation and publishing structure

Examples:
- canonical documentation pages
- docs IA control pages
- docs-owned reference material

#### `context`
The context repository canonically owns this document’s truth.

Use for documents whose primary truth belongs to:
- continuity state
- handoff state
- workflow and automation operating rules
- metadata and lifecycle standards
- sync and drift tracking
- restart prompts and templates
- cross-repo operating control documents

Examples:
- workflow manifest
- automation blueprint
- metadata standard
- lifecycle/versioning policy
- current priorities
- handoff packet
- sync status reports

### Rules

- `repo_owner` must reflect **canonical truth ownership**, not convenience.
- Do not set `repo_owner` based only on where a document was copied or referenced.
- If the source repo and docs repo disagree on implementation truth, `source` remains authoritative for implementation truth.
- If a continuity file summarizes source or docs reality, its `repo_owner` is still `context` if the continuity file itself is canonically owned by the context repo.
- A generated derivative in one repo does not change the canonical owner of the underlying truth.

### Examples

#### Example 1
A source implementation design spec stored in the source repo:

- `repo_owner: source`

#### Example 2
A tutorial page stored in the docs repo:

- `repo_owner: docs`

#### Example 3
A handoff packet summarizing work across all three repos:

- `repo_owner: context`

#### Example 4
A context-repo sync report describing source drift:

- `repo_owner: context`

The file may describe source-truth issues, but the sync report itself is canonically owned by the context repo.

### Canonical reminder

The `repo_owner` field helps machines and humans preserve the three-repo authority model:

- source repo = canonical implementation truth
- docs repo = canonical documentation publishing truth
- context repo = canonical continuity and operating control truth


---


# Boolean Interpretation Rules

### Boolean Interpretation Rules

The following boolean fields must be interpreted consistently:

- `canonical`
- `generated`
- `llm_authored`
- `human_approval_required`

These fields are simple on purpose, but they must not be used casually.

---

### `canonical`

The `canonical` field expresses whether the file itself is a canonical source for its truth class.

#### Allowed values
- `true`
- `false`

#### Interpretation

##### `canonical: true`
Use when the file is an authoritative document for the type of truth it represents.

Examples:
- workflow manifest
- automation blueprint
- metadata standard
- lifecycle/versioning policy
- handoff packet
- current priorities
- architecture summary
- prompts and templates that are intended as the official repo versions

##### `canonical: false`
Use when the file is derivative, generated, auxiliary, or non-authoritative.

Examples:
- sync reports
- drift reports
- generated indexes
- generated recent-change rollups
- machine-produced status ledgers

#### Rules
- `canonical` refers to the file itself, not the upstream truth it may summarize.
- A context-repo report about source-repo drift is usually still `canonical: false`.
- Do not mark generated reports as canonical merely because they are useful.
- A file may be canonically owned by a repo and still be `canonical: false` if it is only a derived report.

---

### `generated`

The `generated` field expresses whether the file is primarily machine-produced or machine-refreshed.

#### Allowed values
- `true`
- `false`

#### Interpretation

##### `generated: true`
Use when the file is expected to be produced or refreshed primarily by automation, with or without LLM assistance.

Examples:
- sync status files
- generated indexes
- automation run ledgers
- recent changes rollups
- drift reports
- staleness status reports

##### `generated: false`
Use when the file is primarily hand-authored or LLM-authored as a document rather than produced by a generation workflow.

Examples:
- standards
- policies
- blueprints
- manifests
- architecture summaries
- current priorities
- prompts
- templates
- session records

#### Rules
- `generated: true` does not mean “fully deterministic.”
- `generated: false` does not mean “written entirely by hand.”
- A document can be LLM-authored and still be `generated: false`.
- Bootstrap seed files may temporarily be `generated: true` if they are being created as placeholders for a file class that is intended to become machine-maintained.

---

### `llm_authored`

The `llm_authored` field expresses whether the primary authored content is expected to come from the LLM.

#### Allowed values
- `true`
- `false`

#### Interpretation

##### `llm_authored: true`
Use when the file’s substantive content is normally drafted or maintained through LLM writing assistance.

Examples:
- manifests
- blueprints
- standards
- architecture summaries
- handoff packet
- current priorities
- prompts
- templates
- session records

##### `llm_authored: false`
Use when the file is primarily machine-generated from structured inputs or maintained manually without LLM-centered authorship.

Examples:
- deterministic sync ledgers
- generated indexes
- structured workflow run summaries
- purely machine-produced inventories

#### Rules
- `llm_authored` is about authorship mode, not review status.
- A file can be both `generated: true` and `llm_authored: false`.
- A file can be both `generated: false` and `llm_authored: true`.
- Omit `llm_authored` only where the profile allows omission; otherwise set it explicitly.

---

### `human_approval_required`

The `human_approval_required` field expresses whether changes to the file class require explicit human approval before canonical acceptance.

#### Allowed values
- `true`
- `false`

#### Interpretation

##### `human_approval_required: true`
Use when the file should not be canonically updated without deliberate human review and acceptance.

Examples:
- standards
- policies
- manifests
- blueprints
- invariants
- architecture summaries
- current priorities
- handoff packet
- prompts and templates

##### `human_approval_required: false`
Use when the file may be maintained automatically or accepted without a special approval gate, assuming normal repo protections are respected.

Examples:
- generated sync reports
- generated indexes
- generated status ledgers
- low-risk machine-maintained reports

#### Rules
- `human_approval_required: false` does not bypass branch protection or repo policy.
- This field describes the file class’s intended governance posture.
- Prefer `true` when in doubt for policy-bearing or meaning-bearing documents.
- Prefer `false` only for low-risk generated artifacts and similar auxiliary outputs.

---

## Common Combinations

The following combinations are expected and healthy.

### Canonical control document
```yaml
canonical: true
generated: false
llm_authored: true
human_approval_required: true
```

### Working-state continuity document

```yaml
canonical: true
generated: false
llm_authored: true
human_approval_required: true
```

### Generated sync/report document

```yaml
canonical: false
generated: true
llm_authored: false
human_approval_required: false
```

### LLM-assisted generated report

```yaml
canonical: false
generated: true
llm_authored: true
human_approval_required: false
```

### Prompt or template

```yaml
canonical: true
generated: false
llm_authored: true
human_approval_required: true
```

---

## Anti-Patterns

Avoid all of the following:

* marking every useful file as `canonical: true`
* marking every LLM-written file as `generated: true`
* setting `human_approval_required: false` on policy-bearing documents
* confusing “describes canonical truth” with “is itself canonical”
* treating these booleans as decorative rather than operational

---

## Rule of Thumb

When uncertain:

* ask whether the file itself is authoritative -> `canonical`
* ask whether the file is primarily machine-produced -> `generated`
* ask whether the substantive writing normally comes from the LLM -> `llm_authored`
* ask whether explicit human approval should be required before acceptance -> `human_approval_required`

---

### Metadata Profile Selection Rules

This standard uses metadata profiles so that documents carry the right amount of metadata for their role.

Do not force every document into the same schema.

The correct profile should be selected based on the document’s function, not just its folder.

---

## Available Profiles

- **Profile A** — Canonical control and policy documents
- **Profile B** — Working-state continuity documents
- **Profile C** — Generated or semi-generated sync/report documents
- **Profile D** — Session and historical records

---

## Profile A — Canonical control and policy documents

Use Profile A for documents that define rules, standards, operating models, governance, or other canonical control truth.

### Typical document types
- `system_standard`
- `system_policy`
- `system_spec`
- `workflow_manifest`
- `automation_blueprint`
- `architecture_summary`
- `system_invariants`
- `system_context`

### Typical examples
- `SYSTEM/DOCUMENT_METADATA_STANDARD.md`
- `SYSTEM/DOCUMENT_LIFECYCLE_AND_VERSIONING_POLICY.md`
- `SYSTEM/WORKFLOW_MANIFEST.md`
- `SYSTEM/AUTOMATION_BLUEPRINT.md`
- `SYSTEM/GITHUB_OPERATIONS_SPEC.md`
- `SYSTEM/WORKFLOW_APPLY_AND_VERIFY_CHECKLIST.md`
- `SYSTEM/PROJECT_CONTEXT.md`
- `SYSTEM/ARCHITECTURE_SUMMARY.md`
- `SYSTEM/SYSTEM_INVARIANTS.md`

### Use this profile when
- the file defines how the system should operate
- the file is authoritative for a rule set or control area
- the file should carry semantic document versioning
- the file should normally be approval-gated

### Core expectation
These are high-importance canonical documents.

---

## Profile B — Working-state continuity documents

Use Profile B for documents that represent the project’s present working state.

### Typical document types
- `current_state`
- `handoff`

### Typical examples
- `CURRENT/HANDOFF_PACKET.md`
- `CURRENT/CURRENT_PHASE.md`
- `CURRENT/CURRENT_PRIORITIES.md`
- `CURRENT/ACTIVE_WORK.md`
- `CURRENT/NEXT_ACTIONS.md`
- `CURRENT/BLOCKERS.md`
- `CURRENT/OPEN_QUESTIONS.md`

### Use this profile when
- the file is intended to describe present state
- the file may change frequently
- the file is important for continuity and restart quality
- the file is meaning-bearing but usually not semantically versioned

### Core expectation
These are canonical continuity files, but not policy documents.

---

## Profile C — Generated or semi-generated sync/report documents

Use Profile C for documents that are primarily generated, refreshed, or assembled from upstream state.

### Typical document types
- `sync_report`
- `drift_report`
- `index`

### Typical examples
- `CURRENT/RECENT_CHANGES.md`
- `SYNC/SOURCE_SYNC_STATUS.md`
- `SYNC/DOCS_SYNC_STATUS.md`
- `SYNC/LAST_VERIFIED_AREAS.md`
- `SYNC/CONTEXT_STALENESS_STATUS.md`
- `SYNC/AUTOMATION_RUN_STATUS.md`
- `SYNC/DRIFT_LOG.md`
- `SESSIONS/INDEX.md`
- `SYSTEM/REPO_MAP.md`
- `SYSTEM/DECISION_LOG_INDEX.md`

### Use this profile when
- the file is primarily machine-produced or machine-refreshed
- the file is derivative rather than policy-bearing
- the file summarizes, indexes, or tracks state
- the file is usually not semantically versioned

### Core expectation
These are usually non-canonical generated artifacts, even when they are useful and important.

---

## Profile D — Session and historical records

Use Profile D for preserved session records and similar historical continuity artifacts.

### Typical document types
- `session_record`

### Typical examples
- `SESSIONS/YYYY/session-YYYY-MM-DD-XX.md`
- historical handoff archive records if you keep them as preserved records

### Use this profile when
- the file represents a past session
- the file is historical rather than current
- the file should remain available for continuity or audit
- the file is not meant to represent present operating state

### Core expectation
These are historical records, not current-state guidance.

---

## Selection Rules

### Rule 1 — Choose by function, not folder alone
A file’s folder is a strong clue, but the deciding factor is the file’s function.

For example:
- a generated index in `SYSTEM/` may still be Profile C
- a control document in `SYSTEM/` is usually Profile A
- a historical handoff record outside `SESSIONS/` may still be Profile D

### Rule 2 — Prefer the highest-governance profile that truly fits
If a file defines rules or operating behavior, prefer Profile A.

Do not downgrade a control document into a lighter profile just because it is short.

### Rule 3 — Current-state meaning belongs in Profile B
If the file exists to tell a fresh reader what is true right now about the project’s working state, it usually belongs in Profile B.

### Rule 4 — Generated summaries belong in Profile C
If the file is primarily machine-produced and derivative, it usually belongs in Profile C.

Even if humans read it often, that does not make it Profile A or B.

### Rule 5 — Historical records belong in Profile D
If the file is preserved mainly as a record of a past session or prior state, use Profile D.

### Rule 6 — Do not overload Profile A
Not every important file is a control document.

Use Profile A only when the file truly defines canonical rules, policy, operating model, or authoritative system framing.

---

## Tie-Breaker Guidance

When a file seems ambiguous, use the following questions in order.

### Question 1
Does this file define rules, standards, governance, or operating behavior?

- If yes, use **Profile A**

### Question 2
Does this file describe the current working state that a fresh reader should use now?

- If yes, use **Profile B**

### Question 3
Is this file primarily generated, derivative, or status-oriented?

- If yes, use **Profile C**

### Question 4
Is this file primarily a historical session or preserved past-state record?

- If yes, use **Profile D**

---

## Common Mappings

### `SYSTEM/*`
Usually **Profile A**, except for generated indexes/maps which are usually **Profile C**.

### `CURRENT/*`
Usually **Profile B**, except `CURRENT/RECENT_CHANGES.md`, which is usually **Profile C**.

### `SYNC/*`
Usually **Profile C**.

### `SESSIONS/INDEX.md`
Usually **Profile C**.

### `SESSIONS/YYYY/*.md`
Usually **Profile D**.

### `BOOTSTRAP_PROMPTS/*`
Usually follow a Profile B-style field set operationally, but they are canonical prompt assets rather than current-state files.

### `TEMPLATES/*`
Usually follow a Profile B-style field set operationally, but they are canonical template assets rather than current-state files.

---

## Rules for Prompts and Templates

Prompts and templates do not need their own separate full profile at this stage.

Treat them as canonical operational assets with a lightweight field set similar to working-state documents:

- canonical
- generated
- llm_authored
- human_approval_required
- refresh_policy
- last_reviewed

Do not force semantic versioning onto them by default unless they later become policy-bearing standards.

---

## Anti-Patterns

Avoid all of the following:

- choosing a profile based only on directory name
- treating every important file as Profile A
- treating generated reports as Profile B because humans read them
- treating historical session files as current-state docs
- creating new ad hoc profiles casually

---

## Rule of Thumb

Use:

- **Profile A** for canonical control truth
- **Profile B** for current continuity truth
- **Profile C** for generated derivative truth
- **Profile D** for historical continuity truth

---

### Frontmatter Field Ordering Convention

Frontmatter field order should be consistent across documents.

This improves:

- human scanability
- diff readability
- metadata validation
- machine parsing predictability
- authoring consistency across the repo

Field order does not change meaning, but stable ordering reduces noise and confusion.

---

## Canonical Ordering Rule

When a field is present, use the following general order:

1. identity fields
2. classification fields
3. authority and governance fields
4. lifecycle and versioning fields
5. generation or refresh fields
6. relationship fields
7. trailing optional notes

Do not reorder fields casually.

---

## Recommended Field Order

### Core order
```yaml
---
id:
title:
doc_type:
status:
version:
repo_owner:
authority_scope:
canonical:
generated:
llm_authored:
human_approval_required:
change_control:
refresh_policy:
generation_method:
session_date:
supersedes:
superseded_by:
last_reviewed:
source_inputs:
generated_from:
related_files:
reviewers:
notes:
---
```

This is the canonical preferred order for Markdown frontmatter in this system.

Not every field applies to every document. Omit fields that do not belong to the document’s profile.

---

## Ordering by Field Group

### 1. Identity fields

Put these first:

* `id`
* `title`

These tell the reader what the file is.

### 2. Classification fields

Put these next:

* `doc_type`
* `status`
* `version`

These tell the reader what kind of document it is and where it is in its lifecycle.

### 3. Authority and governance fields

Put these next:

* `repo_owner`
* `authority_scope`
* `canonical`
* `generated`
* `llm_authored`
* `human_approval_required`
* `change_control`

These tell the reader how the file should be interpreted and governed.

### 4. Refresh and generation fields

Put these next when relevant:

* `refresh_policy`
* `generation_method`
* `session_date`

These tell the reader how the file is maintained or what time-bound event it represents.

### 5. Lifecycle relationship fields

Put these next when relevant:

* `supersedes`
* `superseded_by`

These tell the reader about document succession.

### 6. Review and input fields

Put these next when relevant:

* `last_reviewed`
* `source_inputs`
* `generated_from`

These tell the reader when the file was reviewed and what it depends on.

### 7. Navigation and trailing optional fields

Put these last:

* `related_files`
* `reviewers`
* `notes`

These support navigation and exceptions, but are not the primary identity/governance layer.

---

## Profile-Specific Ordering Guidance

### Profile A — Canonical control and policy documents

Typical order:

```yaml
---
id:
title:
doc_type:
status:
version:
repo_owner:
authority_scope:
canonical:
generated:
llm_authored:
human_approval_required:
change_control:
supersedes:
superseded_by:
last_reviewed:
related_files:
---
```

### Profile B — Working-state continuity documents

Typical order:

```yaml
---
id:
title:
doc_type:
status:
repo_owner:
canonical:
generated:
llm_authored:
human_approval_required:
refresh_policy:
last_reviewed:
source_inputs:
related_files:
---
```

### Profile C — Generated or semi-generated sync/report documents

Typical order:

```yaml
---
id:
title:
doc_type:
status:
repo_owner:
canonical:
generated:
generation_method:
human_approval_required:
last_reviewed:
source_inputs:
generated_from:
related_files:
---
```

### Profile D — Session and historical records

Typical order:

```yaml
---
id:
title:
doc_type:
status:
repo_owner:
canonical:
generated:
llm_authored:
human_approval_required:
session_date:
last_reviewed:
related_files:
---
```

---

## Rules

* Keep `id` first.
* Keep `title` second.
* Keep `doc_type` near the top.
* Put `status` before deeper governance details.
* Put `version` near the top when the file is semantically versioned.
* Put `last_reviewed` after the governance block, not before identity/classification fields.
* Put `related_files` near the end.
* Put `notes` last if used.

---

## Omission Rule

If a field does not apply, omit it.

Do not keep empty placeholders just to preserve visual symmetry.

Examples:

* do not include `version` on files that are not semantically versioned
* do not include `generation_method` on hand-authored control docs
* do not include `session_date` except on session or historical records
* do not include `authority_scope` unless it adds real meaning

---

## Anti-Patterns

Avoid all of the following:

* random field ordering from file to file
* placing `notes` near the top
* burying `status` at the end
* including irrelevant fields as empty placeholders
* changing field order without reason across documents of the same class

---

## Rule of Thumb

A reader should be able to scan frontmatter in this order:

1. what this file is
2. what kind of file it is
3. whether it is current/canonical/generated
4. how it is governed
5. how it is maintained
6. what it relates to

---

### Frontmatter Omission Rules

Frontmatter should be complete enough to be useful, but not padded with irrelevant fields.

If a field does not apply to the document’s role, omit it.

Do not add metadata just for symmetry.

---

## Core Rule

A field should be present only when:

- it is required by the document’s metadata profile, or
- it adds real interpretive, governance, lifecycle, generation, or navigation value

Otherwise, omit it.

---

## Omit Rather Than Fake

Do not use:

- empty strings
- placeholder text such as `TBD`
- meaningless defaults
- decorative values with no operational meaning

Prefer omission or `null` only where this standard explicitly expects `null`.

---

## When to Use `null`

Use `null` only for fields where “intentionally none” is meaningful and the field itself still carries value.

Typical examples:
- `supersedes: null`
- `superseded_by: null`

This makes sense because those fields express document succession, and an explicit “none” is meaningful.

Do not overuse `null` for fields that should simply be absent.

---

## Fields Usually Omitted When Not Applicable

### `version`
Omit when the document is not semantically versioned.

Typical omissions:
- working-state continuity docs
- generated sync reports
- indexes
- session records
- prompts and templates unless later promoted into policy-bearing artifacts

### `authority_scope`
Omit when it does not add meaningful clarity.

Usually present for:
- control docs
- policy docs
- manifests
- blueprints
- major architecture/system summary docs

Usually omitted for:
- current-state files
- sync reports
- session records
- prompts
- templates

### `change_control`
Omit when the document profile does not use it directly.

Usually present for:
- control docs
- policy docs
- major canonical specs

Usually omitted for:
- generated reports
- session records
- lightweight current-state docs unless there is a strong reason to include it

### `refresh_policy`
Omit when the document is not expected to be refreshed in an ongoing operational mode.

Usually present for:
- current-state continuity docs
- prompts
- templates
- some reviewable generated docs

Usually omitted for:
- policy docs
- standards
- fixed historical records

### `generation_method`
Omit when the document is not generated or semi-generated.

Usually present for:
- sync reports
- drift reports
- indexes
- generated summaries

Usually omitted for:
- standards
- policies
- manifests
- blueprints
- hand-authored session records

### `session_date`
Omit except for:
- session records
- historical handoff records
- similar time-bound historical artifacts

### `source_inputs`
Omit when the document is not generated from upstream inputs in a meaningful way.

Usually present for:
- sync reports
- generated summaries
- generated indexes
- staleness/automation status files

Usually omitted for:
- control docs
- policies
- most hand-authored continuity docs

### `generated_from`
Omit unless specific upstream files, workflows, or sources are materially useful to record.

### `reviewers`
Omit unless there is a real operational reason to track reviewer roles or named maintainers in the file itself.

Do not invent reviewer metadata just to simulate a team process.

### `notes`
Omit unless an exceptional case genuinely needs explanation.

Do not use `notes` as a junk drawer.

---

## Required Fields Must Not Be Omitted

If a field is required by the document’s selected profile, do not omit it.

Examples:
- Profile A control docs should not omit `version`
- Profile B working-state docs should not omit `refresh_policy`
- Profile C generated docs should not omit `generation_method`
- Profile D session records should not omit `session_date`

---

## Profile-Based Omission Guidance

### Profile A — Canonical control and policy documents
Usually omit:
- `refresh_policy`
- `generation_method`
- `session_date`
- `source_inputs`
- `generated_from`

Usually keep:
- identity fields
- classification fields
- authority/governance fields
- lifecycle/versioning fields
- `related_files`

### Profile B — Working-state continuity documents
Usually omit:
- `version`
- `authority_scope`
- `change_control`
- `generation_method`
- `session_date`

Usually keep:
- identity fields
- `status`
- `repo_owner`
- `canonical`
- `generated`
- `llm_authored`
- `human_approval_required`
- `refresh_policy`
- `last_reviewed`
- `related_files`

### Profile C — Generated or semi-generated sync/report documents
Usually omit:
- `version`
- `authority_scope`
- `change_control`
- `refresh_policy`
- `session_date`

Usually keep:
- identity fields
- `status`
- `repo_owner`
- `canonical`
- `generated`
- `generation_method`
- `human_approval_required`
- `last_reviewed`
- `source_inputs`
- `related_files`

### Profile D — Session and historical records
Usually omit:
- `version`
- `authority_scope`
- `change_control`
- `refresh_policy`
- `generation_method`
- `source_inputs`

Usually keep:
- identity fields
- `status`
- `repo_owner`
- `canonical`
- `generated`
- `llm_authored`
- `human_approval_required`
- `session_date`
- `last_reviewed`
- `related_files`

---

## Anti-Patterns

Avoid all of the following:

- including every possible field in every file
- leaving empty placeholder fields for visual symmetry
- using `null` where omission is cleaner
- omitting required fields from a profile
- adding fields that do not help interpretation, governance, retrieval, or review

---

## Rule of Thumb

Use this sequence:

1. choose the metadata profile
2. include all required fields for that profile
3. add only optional fields that genuinely help
4. omit the rest

---

### Example Frontmatter by Profile

The following examples show the preferred frontmatter shapes for each metadata profile.

These are examples, not mandates to include every possible optional field.

Use the examples to guide structure, field choice, and ordering.

---

## Profile A — Canonical control and policy documents

Use for:
- standards
- policies
- manifests
- blueprints
- control specs
- major architecture/system framing docs

### Example

```yaml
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
  - SYSTEM/GITHUB_OPERATIONS_SPEC.md
---
```

### Notes

* `version` is expected here
* `authority_scope` is usually valuable here
* `change_control` is usually expected here
* `refresh_policy` and `generation_method` are usually omitted here

---

## Profile B — Working-state continuity documents

Use for:

* current phase
* current priorities
* active work
* next actions
* blockers
* handoff packet

### Example

```yaml
---
id: current-current-priorities
title: Current Priorities
doc_type: current_state
status: current
repo_owner: context
canonical: true
generated: false
llm_authored: true
human_approval_required: true
refresh_policy: llm-assisted
last_reviewed: 2026-04-05
related_files:
  - CURRENT/ACTIVE_WORK.md
  - CURRENT/NEXT_ACTIONS.md
  - CURRENT/BLOCKERS.md
---
```

### Notes

* `version` is usually omitted here
* `refresh_policy` is usually expected here
* `authority_scope` and `change_control` are usually omitted here
* these files are often canonical even though they are frequently updated

---

## Profile C — Generated or semi-generated sync/report documents

Use for:

* sync status files
* drift reports
* recent changes
* indexes
* automation status files

### Example

```yaml
---
id: sync-source-sync-status
title: Source Sync Status
doc_type: sync_report
status: current
repo_owner: context
canonical: false
generated: true
generation_method: deterministic
human_approval_required: false
last_reviewed: 2026-04-05
source_inputs:
  - source repo impact summaries
  - source repo workflow runs
  - current context repo state
related_files:
  - CURRENT/RECENT_CHANGES.md
  - SYNC/LAST_VERIFIED_AREAS.md
---
```

### Notes

* `canonical` is often `false` here
* `generated` is usually `true`
* `generation_method` is expected here
* `version` is usually omitted here
* `source_inputs` is often useful here

---

## Profile D — Session and historical records

Use for:

* session records
* historical handoff archives
* preserved continuity records from completed sessions

### Example

```yaml
---
id: session-2026-04-05-01
title: Session Record - 2026-04-05 - 01
doc_type: session_record
status: historical
repo_owner: context
canonical: true
generated: false
llm_authored: true
human_approval_required: false
session_date: 2026-04-05
last_reviewed: 2026-04-05
related_files:
  - CURRENT/HANDOFF_PACKET.md
  - CURRENT/RECENT_CHANGES.md
  - CURRENT/NEXT_ACTIONS.md
---
```

### Notes

* `session_date` is expected here
* `version` is usually omitted here
* `refresh_policy` is usually omitted here
* `status` is usually `historical`

---

## Lightweight Operational Assets — Prompts and Templates

Prompts and templates do not need their own full profile at this stage, but they should follow a stable lightweight pattern.

### Prompt example

```yaml
---
id: bootstrap-prompt-new-chat-bootstrap
title: New Chat Bootstrap
doc_type: bootstrap_prompt
status: active
repo_owner: context
canonical: true
generated: false
llm_authored: true
human_approval_required: true
refresh_policy: manual
last_reviewed: 2026-04-05
related_files:
  - CURRENT/HANDOFF_PACKET.md
  - SYSTEM/PROJECT_CONTEXT.md
  - SYSTEM/ARCHITECTURE_SUMMARY.md
---
```

### Template example

```yaml
---
id: template-handoff-packet
title: Handoff Packet Template
doc_type: template
status: active
repo_owner: context
canonical: true
generated: false
llm_authored: true
human_approval_required: true
refresh_policy: manual
last_reviewed: 2026-04-05
related_files:
  - CURRENT/HANDOFF_PACKET.md
  - CURRENT/CURRENT_PRIORITIES.md
  - CURRENT/NEXT_ACTIONS.md
---
```

### Notes

* prompts and templates are usually canonical operational assets
* they are usually not semantically versioned by default
* `refresh_policy: manual` is usually the right default

---

## Example Comparison Summary

### Control document

```yaml
canonical: true
generated: false
llm_authored: true
human_approval_required: true
version: 1.0.0
```

### Working-state document

```yaml
canonical: true
generated: false
llm_authored: true
human_approval_required: true
refresh_policy: llm-assisted
```

### Generated sync/report document

```yaml
canonical: false
generated: true
llm_authored: false
human_approval_required: false
generation_method: deterministic
```

### Session record

```yaml
canonical: true
generated: false
llm_authored: true
human_approval_required: false
session_date: 2026-04-05
status: historical
```

---

## Rule of Thumb

If a file’s frontmatter does not resemble one of the examples above, first confirm that:

1. the correct profile was chosen
2. required fields for that profile are present
3. optional fields were added only when they genuinely help

---

### Frontmatter Validation Rules

Frontmatter should eventually be validated automatically, but validation must be introduced in a staged and practical way.

The goal of validation is to improve consistency, machine readability, and trustworthiness without freezing progress.

---

## Validation Objectives

Validation should help ensure that:

- required frontmatter exists where the standard requires it
- required fields for the selected profile are present
- values come from the controlled vocabulary where applicable
- field types are correct
- frontmatter ordering is consistent
- invalid or misleading metadata is caught early
- metadata supports retrieval, review, and continuity correctly

Validation should not become a bureaucratic trap.

---

## Validation Levels

### Level 1 — Presence validation
Check that frontmatter exists on files that require it.

Examples:
- `SYSTEM/*` control docs
- `CURRENT/*`
- `SYNC/*`
- `SESSIONS/*`
- `BOOTSTRAP_PROMPTS/*`
- `TEMPLATES/*`

This is the lightest and safest first enforcement layer.

---

### Level 2 — Required field validation
Check that required fields for the selected profile are present.

Examples:
- Profile A control docs must include `version`
- Profile B working-state docs must include `refresh_policy`
- Profile C generated docs must include `generation_method`
- Profile D session records must include `session_date`

---

### Level 3 — Controlled vocabulary validation
Check that controlled fields use allowed values.

Typical fields:
- `doc_type`
- `status`
- `change_control`
- `refresh_policy`
- `generation_method`
- `repo_owner`

This ensures metadata remains consistent across the repo.

---

### Level 4 — Type validation
Check that fields use the correct data types.

Examples:
- booleans are real booleans
- `related_files` is a list
- `source_inputs` is a list
- `last_reviewed` uses date format
- `session_date` uses date format
- `version` is a semantic version string when required

---

### Level 5 — Consistency validation
Check that metadata combinations make sense together.

Examples:
- a `session_record` should normally use `status: historical`
- a generated sync report should not usually have `canonical: true`
- a control document should not usually omit `human_approval_required`
- a non-generated document should not usually include `generation_method`
- a file with `status: superseded` should usually define `superseded_by`

---

### Level 6 — Ordering and formatting validation
Check that field ordering and formatting are consistent.

Examples:
- `id` first
- `title` second
- `doc_type` near the top
- stable field ordering by profile
- valid YAML syntax
- no empty placeholder junk values

This should be the last strict layer, not the first.

---

## Required Validation Rules

At minimum, a validator should eventually enforce all of the following.

### Rule 1 — Frontmatter required where mandated
If a file class requires frontmatter, missing frontmatter is invalid.

### Rule 2 — Required profile fields must be present
If a profile requires a field, omission is invalid.

### Rule 3 — Controlled vocabulary fields must be valid
If a field uses a controlled vocabulary, values outside that vocabulary are invalid.

### Rule 4 — Field types must be correct
Lists must be lists, booleans must be booleans, and dates must use expected formats.

### Rule 5 — Semantic version required where policy requires it
Files that require semantic document versioning must include a valid `version`.

### Rule 6 — Forbidden noise should be rejected
Avoid:
- empty strings where omission is correct
- placeholder values like `TBD`
- malformed arrays
- malformed booleans
- random ad hoc metadata fields without policy

---

## Recommended Validation by Profile

### Profile A — Canonical control and policy documents
Validate:
- frontmatter exists
- required fields present
- `version` present and valid
- `status` valid
- `repo_owner` valid
- `canonical` present
- `human_approval_required` present
- `change_control` present
- `supersedes` / `superseded_by` logically valid when used

### Profile B — Working-state continuity documents
Validate:
- frontmatter exists
- required fields present
- `refresh_policy` present and valid
- `status` valid
- `repo_owner` valid
- `canonical` present
- `llm_authored` present
- `human_approval_required` present

### Profile C — Generated or semi-generated sync/report documents
Validate:
- frontmatter exists
- required fields present
- `generated: true` is typical and should be reviewed if absent
- `generation_method` present and valid
- `source_inputs` is a list when present
- `version` is normally omitted

### Profile D — Session and historical records
Validate:
- frontmatter exists
- required fields present
- `session_date` present and valid
- `status` is usually `historical`
- `version` is normally omitted

---

## Warning-Level vs Error-Level Validation

Validation should support two severities.

### Warning-level issues
Use warnings for:
- missing optional but useful fields
- unusual but not clearly invalid combinations
- ordering differences
- a field that is technically allowed but suspicious

Warnings should guide cleanup without blocking work immediately.

### Error-level issues
Use errors for:
- missing required frontmatter
- missing required fields
- invalid controlled vocabulary values
- invalid types
- malformed YAML
- invalid date formats
- invalid semantic version strings where required

Errors should block only when the rule is genuinely important.

---

## Staged Adoption Policy

Validation should be introduced in phases.

### Phase 1
Warn only:
- missing frontmatter on target files
- missing required fields
- invalid controlled-vocabulary values

### Phase 2
Block on:
- missing frontmatter
- missing required fields
- malformed YAML
- invalid types

### Phase 3
Add stronger consistency checks:
- suspicious field combinations
- invalid lifecycle relationships
- misuse of semantic versioning
- misuse of generated/control classifications

### Phase 4
Optionally enforce formatting/order consistency once the repo has largely converged

Do not begin by blocking half the repo over styling details.

---

## Validation Exceptions

Exceptions should be rare and explicit.

If a file intentionally deviates from the standard, one of the following should happen:

- the standard is updated to permit the case, or
- the file is documented as a deliberate exception

Do not accumulate silent one-off exceptions.

---

## Anti-Patterns

Avoid all of the following:

- enforcing strict formatting before enforcing basic correctness
- failing CI for historical files before they are in migration scope
- inventing new metadata fields without updating the standard
- allowing invalid controlled vocabulary values to proliferate
- treating warnings and errors as interchangeable

---

## Rule of Thumb

Validation should tighten in this order:

1. frontmatter presence
2. required fields
3. valid vocabulary
4. correct types
5. logical consistency
6. formatting/order polish

---

### Metadata Migration and Adoption Strategy

This metadata standard should be adopted deliberately and incrementally.

The goal is to improve consistency, retrieval quality, lifecycle clarity, and automation-readiness without creating unnecessary churn or blocking useful work.

---

## Core Principle

Adopt the standard in the order that provides the most operational value with the least disruption.

Do not try to retrofit every file in the repo at once.

---

## Adoption Priorities

### Priority 1 — Canonical control documents
Adopt frontmatter first for the highest-value control documents.

Examples:
- `SYSTEM/DOCUMENT_METADATA_STANDARD.md`
- `SYSTEM/DOCUMENT_LIFECYCLE_AND_VERSIONING_POLICY.md`
- `SYSTEM/WORKFLOW_MANIFEST.md`
- `SYSTEM/AUTOMATION_BLUEPRINT.md`
- `SYSTEM/GITHUB_OPERATIONS_SPEC.md`
- `SYSTEM/WORKFLOW_APPLY_AND_VERIFY_CHECKLIST.md`

Why these come first:
- they govern how the system works
- they are cross-repo control surfaces
- they benefit immediately from lifecycle, versioning, and authority metadata
- they are the best place to prove the standard before broader rollout

---

### Priority 2 — Major system summaries and invariants
Adopt frontmatter next for the major context-repo framing documents.

Examples:
- `SYSTEM/PROJECT_CONTEXT.md`
- `SYSTEM/ARCHITECTURE_SUMMARY.md`
- `SYSTEM/SYSTEM_INVARIANTS.md`

Why these come next:
- they are high-value for fresh-chat restart
- they are likely retrieval anchors
- they are meaning-bearing and should be easy to classify and trust

---

### Priority 3 — Current-state continuity documents
Adopt frontmatter next for `CURRENT/*`.

Examples:
- `CURRENT/HANDOFF_PACKET.md`
- `CURRENT/CURRENT_PHASE.md`
- `CURRENT/CURRENT_PRIORITIES.md`
- `CURRENT/ACTIVE_WORK.md`
- `CURRENT/NEXT_ACTIONS.md`
- `CURRENT/BLOCKERS.md`
- `CURRENT/OPEN_QUESTIONS.md`
- `CURRENT/RECENT_CHANGES.md`

Why these come next:
- they are central to continuity
- they change often
- they benefit from clear `status`, `refresh_policy`, and canonical/generated distinctions

---

### Priority 4 — Sync/report documents
Adopt frontmatter next for `SYNC/*` and generated indexes.

Examples:
- `SYNC/SOURCE_SYNC_STATUS.md`
- `SYNC/DOCS_SYNC_STATUS.md`
- `SYNC/LAST_VERIFIED_AREAS.md`
- `SYNC/CONTEXT_STALENESS_STATUS.md`
- `SYNC/AUTOMATION_RUN_STATUS.md`
- `SYNC/DRIFT_LOG.md`
- `SESSIONS/INDEX.md`
- `SYSTEM/REPO_MAP.md`
- `SYSTEM/DECISION_LOG_INDEX.md`

Why these come next:
- they are prime candidates for future automated validation and refresh
- they benefit from clear generated/non-canonical classification
- they are useful for workflow-driven continuity later

---

### Priority 5 — Session records
Adopt frontmatter next for `SESSIONS/YYYY/*`.

Why these come after current and sync docs:
- they are important, but usually historical rather than active operating truth
- they benefit from consistent metadata, but are lower priority than active control/current-state docs

---

### Priority 6 — Prompts and templates
Adopt frontmatter next for:
- `BOOTSTRAP_PROMPTS/*`
- `TEMPLATES/*`

Why these come here:
- they are canonical operational assets
- they benefit from clear classification
- they are usually stable enough to update in batches

---

### Priority 7 — Docs repo canonical Markdown
Adopt frontmatter next for important docs-repo pages and control docs.

Examples:
- reference pages
- tutorials
- explanation docs
- docs IA/control pages
- normative docs pages

Why these come later:
- the context repo should prove the standard first
- docs repo adoption will be easier once the vocabulary is stable

---

### Priority 8 — Source repo Markdown engineering docs
Adopt frontmatter next for source-repo Markdown files that define engineering intent.

Examples:
- ADRs
- runbooks
- design specs
- implementation plans
- technical notes

Why these come later:
- the pattern should be stable before applying it to engineering documentation
- source repo should avoid churn until the metadata model is clearly working

---

## Migration Strategy by Phase

### Phase 1 — Establish the standard
Complete:
- metadata standard
- lifecycle/versioning policy
- controlled vocabularies
- examples
- field ordering rules
- validation rules
- migration strategy

This phase creates the rules before the broad rollout.

---

### Phase 2 — Retrofit the context repo core
Add frontmatter to:
- control docs
- system summaries
- `CURRENT/*`
- `SYNC/*`
- `SESSIONS/*`
- prompts and templates

This phase gives the context repo the strongest continuity and retrieval gains earliest.

---

### Phase 3 — Introduce light validation
Start with warnings for:
- missing frontmatter where required
- missing required fields
- invalid controlled vocabulary values

Do not block aggressively yet.

---

### Phase 4 — Tighten the context repo
Once most target files comply:
- block on malformed YAML
- block on missing required fields
- block on invalid types
- block on invalid vocabulary values

Still keep formatting/order checks as warnings at first.

---

### Phase 5 — Extend to docs and source Markdown
After the context repo standard is stable:
- apply the standard to docs-repo canonical Markdown
- apply the standard to source-repo engineering Markdown

This should be done in focused batches rather than one giant migration.

---

## Batch Migration Guidance

Migrations should happen in small, coherent batches.

Good batch examples:
- all `SYSTEM/*` control docs
- all `CURRENT/*`
- all `SYNC/*`
- all `SESSIONS/*`
- all `BOOTSTRAP_PROMPTS/*`
- all `TEMPLATES/*`

Avoid giant mixed migrations that touch unrelated document classes at once.

---

## Per-File Migration Procedure

For each file being retrofitted:

1. identify the correct metadata profile
2. choose the correct `doc_type`
3. choose the correct `status`
4. determine whether semantic `version` applies
5. set `repo_owner` based on canonical ownership
6. set boolean interpretation fields carefully:
   - `canonical`
   - `generated`
   - `llm_authored`
   - `human_approval_required`
7. include only required and genuinely useful optional fields
8. order fields according to the convention
9. validate the YAML
10. review whether the metadata actually matches the file’s real role

---

## Change Management Rules During Migration

### Rule 1 — Do not rewrite substantive content unnecessarily
A metadata retrofit should not silently become a major content rewrite unless that is explicitly intended.

### Rule 2 — Separate metadata migration from semantic policy change where possible
If possible:
- one PR for metadata adoption
- another PR for major substantive content changes

This keeps review cleaner.

### Rule 3 — Be honest about uncertainty
If you are unsure whether a file is canonical, generated, or historical, resolve that deliberately rather than guessing.

### Rule 4 — Prefer consistency over premature complexity
Do not add exotic fields just because a single file might theoretically benefit from them.

---

## Treatment of Existing Files Without Frontmatter

Files that predate the standard should be treated as:

- valid historical repo content
- not yet migrated
- not automatically non-compliant unless they are inside the current migration scope or enforcement scope

Do not treat all pre-standard files as broken on day one.

---

## Treatment of Historical Files

Historical files may be migrated more lightly.

For example:
- use the minimum correct profile
- avoid overfitting metadata
- prioritize classification and lifecycle clarity over exhaustive optional metadata

Historical session records should usually get:
- `id`
- `title`
- `doc_type`
- `status`
- `repo_owner`
- `canonical`
- `generated`
- `llm_authored`
- `human_approval_required`
- `session_date`
- `last_reviewed`
- `related_files` when useful

---

## Migration PR Strategy

Recommended PR strategy:

### Good
- `chore(metadata): add frontmatter to SYSTEM control docs`
- `chore(metadata): add frontmatter to CURRENT docs`
- `chore(metadata): add frontmatter to SYNC docs`

### Less good
- one giant PR retrofitting every Markdown file in all repos at once

Smaller PRs are easier to review and easier to correct.

---

## Validation During Migration

During migration:

### Warnings first
Use warnings for:
- missing optional fields
- ordering issues
- suspicious but not clearly invalid combinations

### Errors only for clear breakage
Use errors for:
- malformed YAML
- missing required fields in migrated files
- invalid controlled vocabulary values
- invalid data types

Only enforce against files already in migration scope.

---

## Completion Criteria for a Migration Batch

A migration batch is complete when:

- every target file in the batch has frontmatter
- each file uses the correct profile
- required fields are present
- controlled vocabulary values are valid
- obvious boolean misclassifications are resolved
- the batch passes the currently active validation rules
- the metadata genuinely improves interpretation rather than adding noise

---

## Anti-Patterns

Avoid all of the following:

- retrofitting the whole repo in one uncontrolled pass
- mixing unrelated file classes in one migration PR
- using metadata migration as cover for large semantic rewrites
- inventing file-by-file exceptions without updating the standard
- enforcing strict CI against files that have not yet entered migration scope

---

## Rule of Thumb

Adopt in this order:

1. define the standard
2. retrofit the highest-value control docs
3. retrofit active continuity docs
4. retrofit generated sync/docs support files
5. add light validation
6. tighten validation gradually
7. expand to other repos only after the pattern is stable

---

### Metadata Maintenance Responsibilities

Metadata quality is part of document quality.

This standard requires clear ownership of metadata maintenance so that frontmatter remains trustworthy over time.

The goal is not to create clerical burden. The goal is to ensure that metadata continues to reflect reality well enough to support review, retrieval, continuity, and automation.

---

## Core Principle

The person or process changing a document is responsible for ensuring that the document’s metadata still matches the document’s real role.

Metadata should not be treated as “set once and forgotten.”

---

## Responsibility Model

### 1. Document author or editor
The person updating a document is responsible for checking whether the metadata still fits after the edit.

Typical responsibilities:
- keep `title` and `doc_type` accurate
- update `status` when lifecycle changes
- update `last_reviewed`
- update `version` when semantic versioning applies
- update `supersedes` / `superseded_by` when replacement occurs
- update `related_files` if important relationships changed

### 2. Reviewer
The reviewer is responsible for checking that metadata still matches the document’s actual role and governance posture.

Typical reviewer checks:
- is the correct profile being used
- do the boolean fields make sense
- is `status` correct
- is `version` correct where required
- is the file being treated as more authoritative than it really is
- is the metadata misleading in a way that could confuse retrieval or automation

### 3. Automation
Automation may validate and, where policy allows, refresh metadata on generated files.

Typical automation responsibilities:
- validate required fields
- validate controlled vocabulary values
- validate data types
- refresh generated metadata fields on machine-maintained files where appropriate
- report mismatches or missing metadata

Automation should not silently rewrite approval-gated control metadata unless policy explicitly allows it.

### 4. Repository maintainer
The maintainer is responsible for evolving the standard itself and keeping enforcement practical.

Typical maintainer responsibilities:
- update the metadata standard when needed
- keep controlled vocabularies coherent
- decide when new fields are warranted
- prevent vocabulary sprawl
- stage validation rollout responsibly
- document exceptions deliberately when necessary

---

## Responsibilities by Document Class

### Canonical control and policy documents
For these files, metadata should be reviewed deliberately during every meaningful change.

Particular care is required for:
- `status`
- `version`
- `change_control`
- `supersedes`
- `superseded_by`
- `authority_scope`

These are high-signal fields and should not drift.

### Working-state continuity documents
For these files, metadata maintenance should focus on:
- `status`
- `refresh_policy`
- `last_reviewed`
- boolean correctness

These files change often, so metadata should stay lightweight but honest.

### Generated sync/report documents
For these files, metadata maintenance should focus on:
- `generated`
- `generation_method`
- `last_reviewed`
- `source_inputs` where useful

Automation may maintain much of this over time, but the policy still matters.

### Session and historical records
For these files, metadata maintenance should focus on:
- `status`
- `session_date`
- `last_reviewed`
- correct historical classification

These should not be mislabeled as current-state documents.

### Prompts and templates
For these files, metadata maintenance should focus on:
- `doc_type`
- `status`
- `refresh_policy`
- boolean correctness
- `related_files` when the prompt/template depends on current operating structures

---

## When Metadata Must Be Updated

Metadata should be updated whenever any of the following changes materially:

### Identity or classification changes
Examples:
- the document is renamed conceptually
- `doc_type` changes
- the file moves into a different functional role

### Lifecycle changes
Examples:
- `draft` -> `proposed`
- `proposed` -> `approved`
- `approved` -> `active`
- `current` -> `stale`
- `active` -> `superseded`

### Governance changes
Examples:
- a file becomes approval-gated
- a file becomes auto-commit-eligible
- a file moves from manual maintenance to generated maintenance

### Version-worthy changes
Examples:
- control document policy meaning changes
- a semantically versioned document gains meaningful new scope
- a patch/minor/major version increment is warranted

### Relationship changes
Examples:
- a file supersedes another
- a file gains or loses important related documents
- source inputs change materially for a generated file

---

## Minimum Maintenance Rule

At minimum, every meaningful document update should consider:

- does `status` still match reality
- does `last_reviewed` need updating
- does `version` need updating if applicable
- do boolean interpretation fields still make sense

If the answer is yes, update them as part of the same change.

---

## `last_reviewed` Guidance

`last_reviewed` should be updated when:
- a human consciously reviews the document’s current meaning
- a meaningful metadata correction is made
- a meaningful content change is accepted

It should not be bumped mechanically for trivial formatting-only churn unless that churn also involved real review.

For heavily generated files, `last_reviewed` may reflect the date of the most recent trusted generation/review cycle if that is how the file is maintained.

---

## Version Maintenance Guidance

For documents that require semantic document versioning:

### Author/editor responsibility
Propose the correct version increment.

### Reviewer responsibility
Confirm that the proposed increment matches the actual magnitude of change.

### Rule
Do not change version numbers casually or forget them on meaningful control-document changes.

---

## Supersession Maintenance Guidance

When a document is replaced:

- update the old document’s `status`
- set `superseded_by` on the old document
- set `supersedes` on the replacing document
- ensure both files do not continue to appear equally active unless that overlap is intentional

This is especially important for control, policy, and standards documents.

---

## Generated File Maintenance Guidance

For generated documents:

- metadata should reflect the intended generation model honestly
- bootstrap seed files may start with temporary metadata classifications
- once automation becomes real, metadata should be updated to reflect real generation behavior

Do not leave a bootstrap seed file pretending to be a mature automation artifact forever.

---

## Review Checklist for Metadata Maintenance

When editing a file, review the following:

1. Is the selected profile still correct?
2. Is `doc_type` still correct?
3. Is `status` still correct?
4. Does `version` need to change?
5. Do `canonical`, `generated`, `llm_authored`, and `human_approval_required` still fit?
6. Does `refresh_policy` or `generation_method` still fit?
7. Does `last_reviewed` need updating?
8. Do relationship fields still make sense?

This checklist should become habitual.

---

## Anti-Patterns

Avoid all of the following:

- updating content without updating lifecycle metadata
- changing governance posture without updating metadata
- treating `last_reviewed` as a meaningless timestamp
- forgetting semantic version changes on control documents
- leaving superseded documents marked active
- letting generated-file metadata drift far away from actual generation behavior

---

## Rule of Thumb

The document’s metadata should always answer, truthfully and quickly:

- what kind of file is this
- how authoritative is it
- what state is it in
- how is it maintained
- who should trust it, and how much

---

### Standard Maintenance Rules

This metadata standard is itself a canonical control document and must be maintained deliberately.

It should evolve when needed, but it should not drift casually.

---

## Core Rule

Changes to this standard must improve clarity, consistency, or operational usefulness.

Do not change the standard merely to accommodate one-off habits or isolated file-level preferences.

---

## When This Standard Should Be Updated

Update this standard when any of the following becomes true:

### 1. A new document class becomes common
If the repo begins using a document class that does not fit the existing vocabulary or profiles cleanly, update the standard deliberately.

Examples:
- a new stable class of generated operational docs
- a new class of canonical engineering planning docs
- a new cross-repo continuity artifact type

### 2. A controlled vocabulary needs deliberate expansion
If a new value is genuinely needed for:
- `doc_type`
- `status`
- `change_control`
- `refresh_policy`
- `generation_method`

add it here first before using it broadly.

### 3. The current rules create repeated confusion
If authors or reviewers repeatedly misclassify files, omit useful fields, or misuse lifecycle states, the standard should be clarified.

### 4. Validation needs to become stricter
If the repo has largely adopted the standard and the next step is stronger automated enforcement, update the validation guidance here first.

### 5. Repo operating policy changes materially
If the three-repo authority model, continuity model, or automation model changes in a way that affects metadata interpretation, this standard should be updated to match.

---

## When This Standard Should Not Be Updated

Do not change the standard just because:

- one file was awkward to classify
- a shortcut would save a few minutes in one PR
- a one-time exception exists
- an author prefers a custom field or vocabulary value
- a file could technically be described in multiple ways

In those cases, prefer:
- better application of the current standard
- a deliberate documented exception
- a later review if the pattern becomes recurring

---

## Change Discipline

Because this standard governs interpretation across the repo, changes to it should be:

- deliberate
- reviewed
- semantically versioned
- reflected in related control docs where needed

Typical related docs:
- `SYSTEM/DOCUMENT_LIFECYCLE_AND_VERSIONING_POLICY.md`
- `SYSTEM/WORKFLOW_MANIFEST.md`
- `SYSTEM/AUTOMATION_BLUEPRINT.md`
- `SYSTEM/GITHUB_OPERATIONS_SPEC.md`

---

## Change Expectations by Version Type

### Patch change
Use for:
- wording clarifications
- examples
- typo fixes
- improved explanations without changing meaning

### Minor change
Use for:
- compatible vocabulary expansion
- new examples
- clearer profile guidance
- added validation guidance that does not materially redefine the model

### Major change
Use for:
- changes to profile structure
- changes to core field meaning
- changes to lifecycle interpretation
- changes that would require reclassification of many existing files

Major changes should be rare and deliberate.

---

## Relationship to Existing Files

When this standard changes materially:

1. update the standard itself
2. update examples if needed
3. update related control docs if needed
4. decide whether existing files need migration
5. stage any enforcement changes separately from the rule change when possible

Do not silently change the meaning of metadata across the repo without acknowledging migration impact.

---

## Exception Handling

Exceptions should be rare.

If an exception is truly needed, do one of the following:

- document the exception explicitly
- update the standard to support the recurring case
- keep the exception narrow and temporary

Do not allow undocumented silent exceptions to accumulate.

---

## Review Cadence

This standard should be reviewed when:

- a significant metadata migration batch is completed
- validation is tightened materially
- the automation model changes materially
- the repo structure changes materially
- repeated classification issues appear in review

It does not need constant churn, but it should remain alive.

---

## Anti-Patterns

Avoid all of the following:

- expanding the vocabulary casually
- changing meanings without updating examples
- treating one-off exceptions as proof the standard is wrong
- tightening enforcement before adoption is mature
- letting the standard become decorative rather than operational

---

## Rule of Thumb

This standard should remain:

- small enough to use
- strict enough to trust
- stable enough to build automation around
- flexible enough to evolve deliberately

---

### Canonical Interpretation Rule

If there is any conflict between casual metadata practice, ad hoc frontmatter usage, or undocumented local habits and this standard, this standard governs Markdown document metadata interpretation for the three-repo system until superseded by an approved replacement.

---

## Interpretation Priority

When interpreting document metadata, use this order of precedence:

1. this metadata standard
2. the document lifecycle and versioning policy
3. other approved control documents that explicitly govern the file class
4. the file’s actual frontmatter
5. informal practice or habit

Informal usage must not override the canonical standard.

---

## Conflict Resolution Rule

If a file’s frontmatter appears to conflict with this standard, do not silently normalize the conflict in your head.

Instead:

1. identify the conflict explicitly
2. determine whether the file is wrong, the standard is incomplete, or an exception is needed
3. correct the file or update the standard deliberately

Do not let inconsistent metadata drift become normal.

---

## Authority Reminder

Metadata helps interpret repository authority, but it does not replace repository authority.

The three-repo authority model still governs:

- source repo = canonical implementation truth
- docs repo = canonical documentation publishing truth
- context repo = canonical continuity and operating control truth

If metadata and repo authority appear to disagree, resolve the inconsistency deliberately rather than trusting the metadata blindly.

---

## Final Rule

Metadata is part of the operating system.

It should be treated as real interpretive infrastructure, not decorative header text.

---

## Validation Rules

A metadata validator should eventually check all of the following:

* frontmatter exists where required
* required fields for the profile are present
* date fields use valid format
* booleans are true booleans
* `repo_owner` is valid
* `canonical` and `generated` are not omitted
* `version` exists where required
* `status` is allowed for the file class
* `supersedes` and `superseded_by` are logically consistent where used

This validator should be introduced gradually.

Do not block the whole system on perfect metadata from day one.

---

## Anti-Patterns

Avoid all of the following:

### Decorative metadata

Fields like broad tags or vanity author fields that do not help retrieval, control, or review should not be required.

### Overspecifying trivial notes

Not every tiny note deserves heavy metadata.

### Inconsistent status usage

Do not use `approved`, `active`, `current`, and `historical` interchangeably without policy.

### Pretending generated files are canonical policy

Generated reports are often useful, but that does not make them control documents.

### Treating frontmatter presence as proof of truth

Metadata improves interpretation. It does not replace actual verification.

---

## Adoption Policy

### Immediate adoption recommended

* all new canonical control docs in the context repo
* all new working-state docs in the context repo
* all new sync/report Markdown docs in the context repo
* all new canonical Markdown docs in the docs repo
* all new ADRs/specs/runbooks in the source repo

### Gradual retrofit recommended

* existing context repo control docs
* existing working-state docs
* existing source/docs Markdown specs

### Not required immediately

* retrofitting every historical note before the standard is even established
* adding metadata to code files
* adding frontmatter to workflow YAML

---

## Example Frontmatter by Profile

## Profile A example

```yaml
---
id: system-automation-blueprint
title: Automation Blueprint
doc_type: automation_blueprint
status: approved
version: 1.2.0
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
---
```

## Profile B example

```yaml
---
id: current-current-priorities
title: Current Priorities
doc_type: current_state
status: current
repo_owner: context
canonical: true
generated: false
llm_authored: true
human_approval_required: true
refresh_policy: llm-assisted
last_reviewed: 2026-04-05
staleness_threshold_days: 7
related_files:
  - CURRENT/ACTIVE_WORK.md
  - CURRENT/NEXT_ACTIONS.md
---
```

## Profile C example

```yaml
---
id: sync-source-sync-status
title: Source Sync Status
doc_type: sync_report
status: current
repo_owner: context
canonical: false
generated: true
generation_method: deterministic
human_approval_required: false
last_reviewed: 2026-04-05
source_inputs:
  - source repo impact summary artifacts
  - source repo workflow runs
---
```

## Profile D example

```yaml
---
id: session-2026-04-05-01
title: Session Record - 2026-04-05 - 01
doc_type: session_record
status: historical
repo_owner: context
canonical: true
generated: false
llm_authored: true
human_approval_required: false
session_date: 2026-04-05
last_reviewed: 2026-04-05
related_files:
  - CURRENT/HANDOFF_PACKET.md
---
```

---

## Enforcement Philosophy

This standard should be enforced in a way that improves the system without freezing work.

Recommended order:

1. define the standard
2. apply it to new important docs first
3. retrofit the most important existing docs
4. add validation
5. tighten enforcement only after the repo has largely adopted the standard

Do not start by making half the repo fail CI over metadata gaps that were created before the standard existed.

---

## Canonical Rule

If there is any conflict between casual practice and this standard, this document governs Markdown document metadata policy until superseded by an approved replacement.