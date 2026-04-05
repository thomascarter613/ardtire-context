---
id: system-architecture-summary
title: Architecture Summary
doc_type: architecture_summary
status: draft
version: 1.0.0
repo_owner: context
authority_scope: cross-repo-system-architecture-summary
canonical: true
generated: false
llm_authored: true
human_approval_required: true
change_control: approval-gated
supersedes: null
superseded_by: null
last_reviewed: 2026-04-05
related_files:
  - SYSTEM/PROJECT_CONTEXT.md
  - SYSTEM/SYSTEM_INVARIANTS.md
  - SYSTEM/WORKFLOW_MANIFEST.md
  - SYSTEM/AUTOMATION_BLUEPRINT.md
---

# Architecture Summary

## Purpose

This file provides a compressed, high-signal summary of the project’s architecture and structural operating model.

Its job is to help a fresh chat, collaborator, or future agent understand:

- the major architectural shape of the system
- the principal structural boundaries
- the role of each repository in the overall operating model
- the difference between primary truth and continuity packaging
- the current intended flow of work across source, docs, context, and chat
- the architectural assumptions that are stable enough to matter across sessions

This file is not intended to replace detailed architecture documents in the authoritative source repository.

Instead, it exists to give a durable architectural orientation that is small enough to read quickly and stable enough to remain useful between sessions.

---

## Usage Rules

1. Use this file for compressed architectural orientation.
2. Do not let this file become a shadow full architecture spec.
3. Keep it aligned with the authoritative source repository.
4. Summarize, do not duplicate.
5. Update this file when meaningful structural or operating-boundary changes occur.
6. This file should align with:
   - `SYSTEM/PROJECT_CONTEXT.md`
   - `SYSTEM/SYSTEM_INVARIANTS.md`
   - `SYSTEM/REPO_MAP.md`
   - relevant architecture truth in the source repository
   - current docs-repo structure where documentation architecture matters

---

## Architecture Snapshot

- **Architecture state:** [proposed / partially established / established / evolving]
- **Primary architectural concern right now:** [short summary]
- **Current operating model:** source repo + docs repo + context repo + chat sessions
- **Primary truth boundary:** implementation truth in source repo
- **Primary publishing boundary:** docs truth in docs repo
- **Primary continuity boundary:** handoff and working-memory truth in context repo
- **Last materially reviewed:** YYYY-MM-DD

---

## Plain-Language Summary

Describe the architecture in plain language.

This section should answer:
- What are the main structural parts of the overall system?
- How do they relate to each other?
- What is the operational architecture of the workflow itself?
- Where does durable truth live?
- Where does temporary reasoning live?

[insert concise plain-language summary]

---

## Architectural Layers

The project should be understood as a set of distinct layers.

### 1. Implementation layer
This is the actual product/system implementation.

It lives primarily in the **source repository**.

Typical contents include:
- code
- tests
- contracts/specifications
- migrations
- technical architecture decisions
- implementation-facing documentation
- operational engineering truth

This layer answers:
- what the system actually does
- how it is structured in code
- what is authoritative about runtime or engineering behavior

### 2. Documentation/publishing layer
This is the structured reader-facing explanation and publishing surface.

It lives primarily in the **docs repository**.

Typical contents include:
- Astro/Starlight docs site
- conceptual docs
- tutorials
- how-to guides
- reference docs
- docs IA and audience structure
- documentation navigation and publishing configuration

This layer answers:
- how the system is explained to readers
- how documentation is organized and published
- how humans are intended to learn and navigate the project

### 3. Continuity/working-memory layer
This is the cross-session continuity system.

It lives primarily in the **context repository**.

Typical contents include:
- current phase
- current priorities
- active work
- handoff packet
- recent changes
- repo map
- system summaries
- sync/drift tracking
- bootstrap prompts and templates

This layer answers:
- what is happening now
- what changed recently
- what should happen next
- how a fresh chat should restart

### 4. Reasoning layer
This is the temporary working conversation space.

It lives in **chat sessions**.

Typical contents include:
- exploration
- synthesis
- drafting
- decomposition
- planning
- review
- iterative problem-solving

This layer is useful but not durable by itself.

Important state should not remain only here if continuity matters.

---

## Repository Architecture

The repository architecture is intentionally separated by responsibility.

### Source repository
- **Role:** canonical implementation truth
- **Architectural responsibility:** product/system structure and implementation reality
- **Failure mode if neglected:** implementation truth becomes ambiguous or outdated elsewhere

### Docs repository
- **Role:** canonical documentation publishing layer
- **Architectural responsibility:** reader-facing explanation and docs information architecture
- **Failure mode if neglected:** published docs drift or become disconnected from actual system truth

### Context repository
- **Role:** canonical AI continuity and handoff layer
- **Architectural responsibility:** restart quality, cross-session continuity, compressed operational context
- **Failure mode if neglected:** new chats must rediscover too much state, continuity degrades, and project reasoning becomes chat-fragile

---

## Authority Boundaries

The project depends on strict architectural authority boundaries.

### Authority order
1. **Source repository**
2. **Docs repository**
3. **Context repository**

### Interpretation

#### Source repository authority
Use the source repository for:
- implementation truth
- code structure
- accepted architecture decisions
- tests and contract truth
- runtime/engineering truth

#### Docs repository authority
Use the docs repository for:
- published docs structure
- tutorials and explanations
- docs navigation and audience organization
- reader-facing documentation truth

#### Context repository authority
Use the context repository for:
- continuity state
- handoff state
- current work orientation
- restart packaging
- sync/drift awareness

The context repository does not outrank implementation truth or published-docs truth.

---

## Information Flow

The intended information flow should usually work like this.

### Flow A — implementation-driven
1. work begins from a requirement, issue, decision, or slice
2. implementation truth is created or updated in the source repository
3. documentation is updated in the docs repository if needed
4. continuity artifacts are updated in the context repository
5. the next chat resumes from updated repo state

### Flow B — planning-driven
1. planning, decomposition, or synthesis begins in chat
2. useful outputs are promoted into the correct repo
3. source truth goes to source repo
4. docs truth goes to docs repo
5. continuity summaries go to context repo
6. the session ends with handoff capture

### Flow C — docs-driven
1. documentation work begins in the docs repository
2. technical claims are verified against source truth
3. docs changes are applied
4. continuity artifacts are refreshed as needed

This flow model is central to the architecture of the overall workflow.

---

## Promotion Model

A key architectural principle is that discussion is not the same as authority.

### Promote to source repository when:
- implementation truth changes
- accepted technical architecture changes
- contracts or system boundaries change
- code-facing requirements change
- engineering truth becomes settled

### Promote to docs repository when:
- published explanation changes
- tutorials or references change
- documentation IA changes
- reader-facing docs need correction or expansion

### Record or summarize in context repository when:
- active priorities change
- active work changes
- session handoff is needed
- recent changes need continuity capture
- sync/drift needs recording
- summaries need refresh for restart quality

This model prevents chat-only decisions from silently becoming truth.

---

## Architectural Goal of the Continuity System

The continuity architecture exists so that project momentum does not depend on one surviving chat thread.

The intended behavior is:

- chat performs temporary reasoning
- repositories store durable project state
- the context repo packages state for fast restart
- a fresh chat can reconstruct useful context from repo state
- continuity survives context-window limits and long-session slowdown

This is not just an organizational convenience.

It is a core architectural property of the workflow.

---

## Structural Boundaries That Must Be Preserved

These boundaries are especially important.

### Boundary 1 — implementation vs summary
Implementation truth must stay in the source repository.

Summaries may exist elsewhere, but they do not replace it.

### Boundary 2 — published docs vs continuity notes
The docs repository is for reader-facing documentation.

The context repository is for continuity and handoff.

They may overlap in subject matter, but not in role.

### Boundary 3 — active state vs durable context
`CURRENT/*` files describe changing operational state.

`SYSTEM/*` files describe more durable orientation.

Do not blur them carelessly.

### Boundary 4 — reasoning vs persistence
Chat is for reasoning.

Repositories are for persistence.

If important project state remains only in chat, the architecture has failed at continuity.

---

## Current Architectural Concerns

List the most important architecture-level concerns right now.

- 
- 
- 
- 
- 

Examples:
- keeping repo authority boundaries crisp
- preventing context-repo bloat
- ensuring session-end state capture is reliable
- keeping docs aligned with source truth
- making restart quality high enough that new chats do not waste time rediscovering state

---

## Architectural Constraints

List constraints that materially shape the architecture.

- source repo must remain implementation-authoritative
- docs repo must remain documentation-authoritative
- context repo must remain continuity-focused rather than becoming a duplicate truth store
- meaningful session outcomes must be persisted
- restart should depend on repository state, not on old chat memory

Add project-specific constraints below:

- 
- 
- 
- 

For durable must-not-break rules, also capture them in:
- `SYSTEM/SYSTEM_INVARIANTS.md`

---

## Architectural Risks

List major architecture-level risks.

- 
- 
- 
- 
- 

Examples:
- context repo becoming stale and misleading
- decisions remaining in chat and never being promoted
- docs diverging from implementation truth
- source truth becoming harder to locate
- current-state files becoming disconnected from actual repo state
- restart quality degrading because handoff discipline is skipped

This section should stay focused on structural risks, not tiny task-level concerns.

---

## Current Architectural State

Summarize where the project stands architecturally right now.

Questions this section should answer:
- Is the architecture mostly defined, partially defined, or still fluid?
- Which structural areas are settled?
- Which structural areas are still evolving?
- What architectural work is still most important?

[insert summary]

---

## What a New Chat Must Understand

A new chat reading this file should understand:

- the project has a deliberate multi-repo architecture
- repository roles are separated on purpose
- durable truth does not live mainly in chat
- the context repository exists to package continuity, not replace authority
- the right startup order is context first, then source verification, then docs as needed
- promotion and handoff are architectural concerns, not just clerical habits

If this file does not make those points clear, it needs revision.

---

## What This File Should Not Try to Do

This file should not:

- replace detailed source-repo architecture documents
- track minute-by-minute work status
- become a giant design essay
- duplicate the handoff packet
- duplicate current priorities
- duplicate the full repo map
- try to encode every possible implementation detail

Its job is high-signal architectural orientation.

---

## Relationship to Other Files

Use this file together with:

- `SYSTEM/PROJECT_CONTEXT.md` for overall durable project orientation
- `SYSTEM/SYSTEM_INVARIANTS.md` for must-not-break rules
- `SYSTEM/REPO_MAP.md` for repository contents and navigation
- `CURRENT/HANDOFF_PACKET.md` for immediate session continuity
- `CURRENT/ACTIVE_WORK.md` for the exact current slice
- `CURRENT/CURRENT_PRIORITIES.md` for ordered importance

A fresh chat should typically read this file after the primary `CURRENT/*` files.

---

## Notes for the Next Chat

Use this section for durable architecture-orientation notes.

Examples:
- what architectural misunderstanding to avoid
- what structural boundary is often blurred incorrectly
- what part of the architecture should be verified before changing docs or context
- what aspect of the architecture is still evolving

- 
- 
- 
- 

---

## Update Guidance

Update this file when:

- repository roles change materially
- authority boundaries change materially
- the promotion model changes materially
- major structural assumptions change
- the continuity architecture changes
- the project’s architecture becomes defined enough that this summary needs to catch up
- the existing summary becomes misleading

Do not update this file for minor session churn.

It should change less often than current-state files and more often than true invariants.

---

## Maintenance Standard

This file should always be:

- structurally accurate
- concise relative to full architecture documentation
- clear about boundaries and flow
- useful to humans and LLMs
- aligned with authoritative repo truth
- strong enough to reduce restart confusion

If this file becomes vague, stale, or duplicative, fresh chats will misunderstand how the project is actually organized.