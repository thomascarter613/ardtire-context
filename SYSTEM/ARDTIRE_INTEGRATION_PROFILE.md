# Ardtire Integration Profile

## Purpose

This document defines how Ardtire implements and consumes the Agent OS ecosystem.

It is the project-specific integration profile that maps the general platform model to the concrete Ardtire project structure.

It exists to answer the practical question:

**How does Ardtire fit into the Agent OS method and toolkit model?**

This document is project-specific. It does not define general ecosystem doctrine. It defines how Ardtire conforms to that doctrine.

---

## Scope

This profile applies to the Ardtire project repositories:

- `ardtire-source`
- `ardtire-context`
- `ardtire-docs`

It also defines how those repositories relate to:

- `agent-os-method`
- `agent-os-toolkit`

This document covers:

- repo role mapping
- canonical truth mapping
- continuity mapping
- docs/source relationship rules
- expected validation boundaries
- initial adapter assumptions
- Ardtire-specific constraints and operating expectations

This document does not replace the general project adapter specification. It is Ardtire’s first concrete implementation of that specification.

---

## Project Identity

### Project identifier
`ardtire`

### Project name
Ardtire

### Project type
Civic governance platform

### Project role in ecosystem
First reference implementation and first serious consumer of the Agent OS method and toolkit.

### Current architectural status
Foundational project and proving ground for:
- multi-repo truth separation
- continuity-driven AI collaboration
- source/docs/context synchronization
- project adapter design
- reusable toolkit extraction

---

## Repository Mapping

Ardtire is composed of three canonical project repositories.

### `ardtire-source`
Role:
Implementation truth

Purpose:
Contains the application source, implementation artifacts, tests, and source-level technical truth for Ardtire.

### `ardtire-context`
Role:
Continuity truth

Purpose:
Contains the active project continuity layer, including handoff state, summaries, session history, priorities, blockers, drift visibility, and project-scoped operational prompts.

### `ardtire-docs`
Role:
Documentation truth

Purpose:
Contains the docs-site code and publishable documentation surface for Ardtire.

---

## Platform Relationship Mapping

Ardtire consumes the shared platform layer.

### `agent-os-method`
Ardtire uses this repo as the normative source for:
- repo topology doctrine
- separation rules
- adapter specification
- lifecycle and workflow standards
- validation and promotion rules

### `agent-os-toolkit`
Ardtire uses or will use this repo as the reusable implementation source for:
- scaffolding
- validation helpers
- sync/drift tooling
- prompt packaging
- generation helpers
- adapter-aware automation
- reusable workflow utilities

---

## Canonical Truth Mapping

Ardtire adopts the following truth ownership model.

### Implementation truth
Canonical owner:
`ardtire-source`

Examples:
- source code
- tests
- infra definitions
- migrations
- implementation architecture
- runtime configuration
- implementation-facing technical decisions

### Continuity truth
Canonical owner:
`ardtire-context`

Examples:
- active work state
- handoff packets
- current priorities
- blockers
- open questions
- recent changes log
- project/system summaries
- session records
- sync status
- drift log
- project-scoped AI operating prompts

### Documentation truth
Canonical owner:
`ardtire-docs`

Examples:
- docs site code
- docs content
- docs structure
- public/project reference pages
- docs publishing assets
- docs deployment configuration

---

## Ardtire Repo Boundary Rules

### `ardtire-source` must not be used as:
- a continuity store
- a substitute for session memory
- a substitute for docs-site publication
- a dumping ground for reusable platform tooling

### `ardtire-context` must not be used as:
- the canonical home of implementation code
- the canonical home of public docs content
- the canonical home of reusable platform doctrine
- a substitute for source truth or docs truth

### `ardtire-docs` must not be used as:
- the canonical home of implementation details that belong in source
- the canonical home of continuity state
- the canonical home of reusable platform standards

---

## Current Continuity Structure

Ardtire currently uses the context repo as a structured operational memory surface, with dedicated areas for current state, prompts, sessions, sync tracking, system summaries, and templates.

Observed continuity areas include:

- `CURRENT/`
- `PROMPTS/`
- `SESSIONS/`
- `SYNC/`
- `SYSTEM/`
- `TEMPLATES/` :contentReference[oaicite:0]{index=0}

This is aligned with the intended role of `ardtire-context` as the canonical continuity layer.

### Current-state files
Ardtire continuity currently includes files such as:

- `CURRENT/ACTIVE_WORK.md`
- `CURRENT/BLOCKERS.md`
- `CURRENT/CURRENT_PHASE.md`
- `CURRENT/CURRENT_PRIORITIES.md`
- `CURRENT/HANDOFF_PACKET.md`
- `CURRENT/NEXT_ACTIONS.md`
- `CURRENT/OPEN_QUESTIONS.md`
- `CURRENT/RECENT_CHANGES.md` :contentReference[oaicite:1]{index=1}

These files collectively define the live operational picture of the project.

### Session continuity
Ardtire maintains session records under `SESSIONS/`, including dated entries and an index. :contentReference[oaicite:2]{index=2}

### Sync and drift continuity
Ardtire tracks cross-repo synchronization state under `SYNC/`, including docs sync status, source sync status, drift logs, and last verified areas. :contentReference[oaicite:3]{index=3}

### System continuity
Ardtire maintains broader system-level continuity summaries under `SYSTEM/`, including architecture summary, project context, repo map, implementation order, system invariants, and workflow manifest. :contentReference[oaicite:4]{index=4}

---

## Prompt and Workflow Integration

Ardtire currently maintains a substantial prompt library in `ardtire-context/PROMPTS/`, including:

- bootstrap prompts
- operating prompts
- task prompts
- user shortcut prompts
- workflow prompts
- legacy prompts :contentReference[oaicite:5]{index=5}

### Ardtire prompt policy
These prompts should be treated as Ardtire-scoped unless and until they are explicitly generalized.

That means:

- prompts with Ardtire-specific assumptions remain in `ardtire-context`
- prompts that prove reusable should be extracted and parameterized into `agent-os-toolkit`
- prompt doctrine or prompt design standards should live in `agent-os-method`

### Legacy prompt handling
The presence of `LEGACY_PROMPTS/` indicates transitional material. Those prompts should be reviewed and classified as:

- archive only
- Ardtire-specific and still active
- candidates for extraction into reusable toolkit assets
- superseded by newer structured prompts :contentReference[oaicite:6]{index=6}

---

## Source/Docs Relationship Rules for Ardtire

Ardtire requires disciplined synchronization between implementation and documentation, while preserving separate truth ownership.

### Rule 1
`ardtire-source` owns implementation truth.

### Rule 2
`ardtire-docs` owns docs truth.

### Rule 3
`ardtire-context` tracks whether source and docs appear synchronized, but does not override either repo’s truth.

### Rule 4
Changes in implementation that affect behavior, architecture, usage, deployment, or public understanding should trigger docs review.

### Rule 5
Documentation changes that imply implementation claims should be checked against source truth.

### Rule 6
If source and docs disagree, the disagreement should be recorded in continuity artifacts until resolved rather than silently overwritten.

---

## Continuity-Driven Working Model

Ardtire’s working model assumes that AI collaboration requires durable state outside transient chat history.

Therefore, Ardtire uses `ardtire-context` to preserve:

- where work currently stands
- what changed recently
- what remains open
- what the next actions are
- how source/docs/context relate
- what assumptions are active
- what prompts/workflows assist continuation

This continuity layer is not optional decoration. It is a core part of how Ardtire is intended to be built.

---

## Initial Project Adapter Mapping

Ardtire should implement the first concrete project adapter according to `PROJECT_ADAPTER_SPEC.md`.

### Logical repo map
- `source` → `ardtire-source`
- `context` → `ardtire-context`
- `docs` → `ardtire-docs`

### Canonical truth map
- `implementation` → `source`
- `continuity` → `context`
- `documentation` → `docs`

### Required continuity entrypoints
Ardtire should treat the following continuity artifacts as first-class adapter targets:

- active work file
- handoff packet
- recent changes log
- session index
- sync status files
- drift log
- project/system summary files

### Adapter design goal
Ardtire-specific paths, commands, and conventions should be expressed in its project adapter rather than hardcoded into toolkit logic.

---

## Expected Validation Boundaries

Ardtire should eventually define at least three validation boundaries.

### 1. Source validation boundary
Applies to `ardtire-source`

Expected checks may include:
- install
- lint
- typecheck
- tests
- build
- architecture-sensitive review where appropriate

### 2. Docs validation boundary
Applies to `ardtire-docs`

Expected checks may include:
- docs install
- docs build
- lint/format checks if used
- content structure checks
- link/reference checks if available

### 3. Context integrity boundary
Applies to `ardtire-context`

Expected checks may include:
- required continuity files present
- continuity structure validity
- template/format consistency
- sync metadata sanity checks
- stale-state advisories
- prompt library integrity checks where useful

These boundaries may start simple and mature over time.

---

## Ardtire-Specific Constraints

Ardtire has project characteristics that matter for how the Agent OS model should be applied.

### Domain sensitivity
Ardtire is not a toy project. It is a civic governance platform, which means:
- correctness matters
- policy clarity matters
- public-facing explanations matter
- traceability of decisions matters
- docs/source drift can become especially harmful

### Cross-surface coherence requirement
Because the project includes implementation, governance-facing understanding, and AI continuity, inconsistencies between source, docs, and context must be actively managed.

### Long-horizon development requirement
Ardtire is being developed through iterative AI-assisted work across sessions. This increases the importance of:
- continuity discipline
- decision indexing
- session capture
- repo maps
- explicit drift tracking

---

## Extraction and Reuse Rules

Ardtire is both a product and a proving ground for reusable platform assets.

Therefore, some assets first created in Ardtire may later be extracted into platform repos.

### Extraction rule
An Ardtire-born asset may move to the platform layer only if it has been shown to be reusable or can be cleanly generalized.

### Destination rule
- reusable doctrine/specification → `agent-os-method`
- reusable executable asset/template/prompt pack/script → `agent-os-toolkit`

### Ardtire preservation rule
When extracting a reusable pattern, Ardtire should retain only:
- its project-specific configuration
- its project-specific instance
- references to the extracted platform asset if needed

---

## Current Maturity Signals

Ardtire already demonstrates several strong signs of conformance to the intended model.

### Evidence of continuity discipline
Structured current-state, sessions, sync, system, and template directories exist in `ardtire-context`. :contentReference[oaicite:7]{index=7}

### Evidence of prompt/workflow formalization
Ardtire already contains a categorized prompt library rather than relying only on ad hoc chat prompts. :contentReference[oaicite:8]{index=8}

### Evidence of docs separation
Ardtire has a dedicated docs repo with substantial independent docs-site structure. :contentReference[oaicite:9]{index=9}

### Evidence of source separation
Ardtire has a dedicated source repo boundary, even if its implementation contents are still early. :contentReference[oaicite:10]{index=10}

These are strong signals that Ardtire is already aligned with the intended five-repo ecosystem.

---

## Current Risks and Watchpoints

### 1. Premature extraction risk
Do not move Ardtire-specific prompts, workflows, or scripts into platform repos before they are actually generalized.

### 2. Context bloat risk
`ardtire-context` can become too broad if every internal markdown artifact is placed there without classification.

### 3. Docs/source ambiguity risk
Ardtire must continue to treat docs and source as distinct truths, especially as features begin to mature.

### 4. Legacy carryover risk
Older transitional assets should not remain indefinitely half-canonical and half-archival.

### 5. Toolkit contamination risk
As toolkit work begins, resist hardcoding Ardtire-specific names, paths, or assumptions into reusable code.

---

## Initial Governance Expectations for Ardtire

1. Ardtire must continue to preserve source, context, and docs as separate canonical surfaces.
2. Active project continuity should be captured in `ardtire-context`, not left solely in chat.
3. Source changes with documentation implications should trigger docs review.
4. Docs changes making implementation claims should be checked against source truth.
5. Assets created during Ardtire development should be classified before being promoted into platform repos.
6. Ardtire should serve as a reference implementation, not as a dumping ground for reusable assets that lack classification.
7. Adapter-driven integration should be preferred over hardcoded project assumptions.

---

## Summary

Ardtire is the first concrete project implementation within the Agent OS ecosystem.

It is composed of three project repositories:

- `ardtire-source` for implementation truth
- `ardtire-context` for continuity truth
- `ardtire-docs` for documentation truth

It consumes the shared platform layer:

- `agent-os-method` for doctrine and standards
- `agent-os-toolkit` for reusable execution machinery

Ardtire’s current structure already reflects strong alignment with this model through its dedicated context, docs, and source repo boundaries and its continuity-oriented file organization. :contentReference[oaicite:11]{index=11}

This document is the governing Ardtire integration reference unless superseded by a later approved revision.