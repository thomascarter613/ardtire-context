# Ardtire Project Adapter

## Purpose

This document is the first concrete project adapter instance for the Agent OS ecosystem.

It defines the project-specific mappings, commands, paths, validation entrypoints, and conventions that allow `agent-os-toolkit` to operate against Ardtire without hardcoding Ardtire-specific assumptions into reusable toolkit assets.

This document implements the contract defined by `agent-os-method/docs/specs/PROJECT_ADAPTER_SPEC.md`.

---

## Project Identity

- **project_id:** `ardtire`
- **project_name:** `Ardtire`
- **project_description:** Civic governance platform and first reference implementation of the Agent OS model.
- **project_status:** active-foundation

---

## Repository Mapping

### Source Repo
- **logical_role:** source
- **repo_name:** `ardtire-source`
- **local_path:** `../ardtire-source`

### Context Repo
- **logical_role:** context
- **repo_name:** `ardtire-context`
- **local_path:** `../ardtire-context`

### Docs Repo
- **logical_role:** docs
- **repo_name:** `ardtire-docs`
- **local_path:** `../ardtire-docs`

---

## Canonical Truth Mapping

- **implementation_truth:** `ardtire-source`
- **continuity_truth:** `ardtire-context`
- **documentation_truth:** `ardtire-docs`

---

## Required Continuity Entry Points

### Current State
- `CURRENT/ACTIVE_WORK.md`
- `CURRENT/BLOCKERS.md`
- `CURRENT/CURRENT_PHASE.md`
- `CURRENT/CURRENT_PRIORITIES.md`
- `CURRENT/HANDOFF_PACKET.md`
- `CURRENT/NEXT_ACTIONS.md`
- `CURRENT/OPEN_QUESTIONS.md`
- `CURRENT/RECENT_CHANGES.md`

### Sessions
- `SESSIONS/INDEX.md`
- `SESSIONS/2026/`

### Sync and Drift
- `SYNC/SOURCE_SYNC_STATUS.md`
- `SYNC/DOCS_SYNC_STATUS.md`
- `SYNC/DRIFT_LOG.md`
- `SYNC/LAST_VERIFIED_AREAS.md`

### System Context
- `SYSTEM/ARCHITECTURE_SUMMARY.md`
- `SYSTEM/AUTOMATION_BLUEPRINT.md`
- `SYSTEM/DECISION_LOG_INDEX.md`
- `SYSTEM/DOMAIN_SUMMARY.md`
- `SYSTEM/IMPLEMENTATION_ORDER.md`
- `SYSTEM/PROJECT_CONTEXT.md`
- `SYSTEM/REPO_MAP.md`
- `SYSTEM/SYSTEM_INVARIANTS.md`
- `SYSTEM/WORKFLOW_MANIFEST.md`

---

## Path Mapping

### Source Paths
- **source_root:** `/`
- **source_docs_root:** `/docs` if introduced later
- **source_tests_root:** `/tests` if introduced later
- **source_config_root:** `/`

### Context Paths
- **context_root:** `/`
- **current_state_root:** `/CURRENT`
- **prompts_root:** `/PROMPTS`
- **sessions_root:** `/SESSIONS`
- **sync_root:** `/SYNC`
- **system_root:** `/SYSTEM`
- **templates_root:** `/TEMPLATES`

### Docs Paths
- **docs_root:** `/`
- **docs_content_root:** `/src/data`
- **docs_pages_root:** `/src/pages`
- **docs_assets_root:** `/src/assets`
- **docs_public_root:** `/public`

---

## Command Mapping

> Replace placeholder commands with exact validated commands as the repos become operational.

### Source Repo Commands
- **install**
  - repo: `ardtire-source`
  - run: `pnpm install`
  - required: true
- **build**
  - repo: `ardtire-source`
  - run: `pnpm build`
  - required: true
- **test**
  - repo: `ardtire-source`
  - run: `pnpm test`
  - required: true
- **lint**
  - repo: `ardtire-source`
  - run: `pnpm lint`
  - required: true
- **typecheck**
  - repo: `ardtire-source`
  - run: `pnpm typecheck`
  - required: false

### Docs Repo Commands
- **install**
  - repo: `ardtire-docs`
  - run: `pnpm install`
  - required: true
- **docs_build**
  - repo: `ardtire-docs`
  - run: `pnpm build`
  - required: true
- **lint**
  - repo: `ardtire-docs`
  - run: `pnpm lint`
  - required: false
- **typecheck**
  - repo: `ardtire-docs`
  - run: `pnpm astro check`
  - required: false

### Context Repo Commands
- **context_validate**
  - repo: `ardtire-context`
  - run: `TBD`
  - required: false
- **sync_check**
  - repo: `ardtire-context`
  - run: `TBD`
  - required: false

---

## Validation Gates

### Source Validation Gate
- **blocking:** true
- **repo:** `ardtire-source`
- **checks:**
  - install succeeds
  - lint passes
  - tests pass
  - build passes
  - typecheck passes when configured

### Docs Validation Gate
- **blocking:** true
- **repo:** `ardtire-docs`
- **checks:**
  - install succeeds
  - docs build passes
  - lint passes when configured
  - astro/type checks pass when configured

### Context Integrity Gate
- **blocking:** advisory until automated
- **repo:** `ardtire-context`
- **checks:**
  - required continuity files exist
  - no broken continuity structure
  - handoff/current/sync/system areas remain present
  - sync artifacts remain internally consistent
  - stale areas are identified where possible

---

## Branch and Change Conventions

> Replace defaults with actual project conventions once finalized.

- **default_branch:** `main`
- **branch_naming_pattern:** `type/short-description`
- **pr_required_for_protected_branch:** true
- **direct_commits_to_protected_branch:** false

### Suggested branch types
- `feat/...`
- `fix/...`
- `docs/...`
- `context/...`
- `chore/...`
- `refactor/...`

---

## Docs/Source Relationship Rules

- Source owns implementation truth.
- Docs owns documentation truth.
- Context tracks sync state between them.
- Source changes affecting behavior, architecture, setup, operations, or user-facing capability should trigger docs review.
- Docs changes making implementation claims should be verified against source.
- Any unresolved mismatch should be recorded in context artifacts rather than silently ignored.

---

## Prompt and Workflow Rules

### Ardtire-Scoped Prompts
These remain in `ardtire-context` unless generalized:
- bootstrap prompts
- operating prompts
- task prompts
- workflow prompts
- user shortcut prompts

### Reusable Prompt Candidates
A prompt may be extracted to `agent-os-toolkit` when:
- it is not dependent on Ardtire-specific naming or paths
- it can be parameterized
- it expresses a reusable workflow pattern

### Prompt Doctrine
Prompt design rules and prompt classification doctrine belong in `agent-os-method`, not here.

---

## Known Deviations / Current Transitional State

- `ardtire-source` is still early and may not yet expose all declared commands.
- `context_validate` and `sync_check` are defined conceptually but not yet implemented as stable commands.
- Some continuity and prompt assets may still be transitional and require later classification or extraction.
- Validation automation is expected to mature over time.

---

## Compatibility Declaration

- **method_version_target:** `v0-initial`
- **toolkit_version_range:** `v0-initial`
- **known_deviations:**
  - adapter currently documented before being fully machine-enforced
  - some commands remain placeholders pending repo implementation maturity

---

## Initial Extraction Guidance

Assets first developed in Ardtire should remain project-local unless one of the following is true:

1. they define reusable doctrine → move to `agent-os-method`
2. they implement reusable machinery → move to `agent-os-toolkit`

Until then, Ardtire remains the canonical owner.

---

## Summary

This adapter defines the first concrete mapping between the Agent OS platform and a real project.

Ardtire exposes:
- `ardtire-source` as implementation truth
- `ardtire-context` as continuity truth
- `ardtire-docs` as documentation truth

This adapter should be refined as Ardtire’s commands, validation gates, and toolkit integration become more concrete.