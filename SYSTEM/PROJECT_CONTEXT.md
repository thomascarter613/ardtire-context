---
id: system-project-context
title: Project Context
doc_type: system_context
status: draft
version: 1.0.0
repo_owner: context
authority_scope: cross-repo-project-continuity-context
canonical: true
generated: false
llm_authored: true
human_approval_required: true
change_control: approval-gated
supersedes: null
superseded_by: null
last_reviewed: 2026-04-05
related_files:
  - SYSTEM/ARCHITECTURE_SUMMARY.md
  - SYSTEM/SYSTEM_INVARIANTS.md
  - SYSTEM/WORKFLOW_MANIFEST.md
  - SYSTEM/AUTOMATION_BLUEPRINT.md
---

# Project Context

## Purpose

This file provides the highest-value, compressed overview of the project as a whole.

Its job is to give a fresh chat, collaborator, or future agent enough durable context to understand:

- what the project is
- why it exists
- what problem it is solving
- who it is for
- what the current operating model is
- how the three-repository system works
- what kinds of truth live in which places
- what constraints and assumptions shape current work

This file is intentionally broader than `CURRENT/*` files and more stable than session-level artifacts.

It should be detailed enough to orient a new chat, but compact enough to remain readable and maintainable.

---

## Usage Rules

1. Use this file for durable project orientation, not fast-changing session detail.
2. Keep this file aligned with authoritative repository truth.
3. Do not let this file become a shadow implementation spec or a shadow docs site.
4. Update this file when the project’s fundamental context changes materially.
5. This file should align with:
   - `README.md`
   - `SYSTEM/ARCHITECTURE_SUMMARY.md`
   - `SYSTEM/SYSTEM_INVARIANTS.md`
   - `SYSTEM/REPO_MAP.md`
   - current authoritative source and docs repo state

---

## Project Snapshot

- **Project name:** [insert project name]
- **Short description:** [one-sentence description]
- **Current macro-state:** [e.g. planning / pre-implementation / implementation / docs expansion / continuity-system setup]
- **Primary domain:** [domain or product area]
- **Primary user/operator:** [who is driving the work]
- **Working model:** human + ChatGPT + GitHub repositories
- **Repository model:** source repo + docs repo + context repo
- **Current emphasis:** [what the project is most focused on now]

---

## Plain-Language Description

Describe the project in simple, direct terms.

This section should answer:
- What is the project?
- What is it trying to become?
- What kind of system or product is it?
- What is being built, documented, or organized?

[insert concise project description]

---

## Why This Project Exists

Explain the project’s purpose and motivation.

Questions this section should answer:
- What problem does the project solve?
- Why does it matter?
- Why is it worth building correctly?
- What practical need or strategic goal does it serve?

[insert explanation]

---

## What Makes This Project Different

Describe anything distinctive about how this project is being developed or operated.

Examples:
- heavy use of ChatGPT as a planning and implementation partner
- GitHub repositories used as durable external project memory
- a separate documentation site
- an explicit continuity workflow across chat sessions
- unusually strong emphasis on source-of-truth boundaries and restart quality

[insert explanation]

---

## Core Operating Model

This project operates using a three-repository model plus chat sessions as temporary reasoning space.

### Source repository
The source repository is the **canonical implementation truth**.

It should contain:
- source code
- tests
- contracts/specifications
- migrations
- implementation-facing architecture truth
- operational engineering truth

### Docs repository
The docs repository is the **canonical documentation publishing layer**.

It should contain:
- Astro/Starlight documentation site
- reader-facing documentation
- tutorials
- how-to guides
- conceptual documentation
- reference material
- docs-site structure and publishing configuration

### Context repository
The context repository is the **canonical AI working-memory and continuity layer**.

It should contain:
- current priorities
- active work
- handoff state
- recent changes
- system summaries
- sync/drift awareness
- templates and bootstrap prompts for restarting work cleanly

### Chat sessions
Chat sessions are the **temporary reasoning workspace**.

They are useful but non-durable.

Important project state should not remain only in chat if continuity matters.

---

## Authority Model

When information conflicts across repositories, the authority order is:

1. **Source repository** — implementation truth
2. **Docs repository** — documentation publishing and presentation truth
3. **Context repository** — continuity, handoff, and working-memory packaging

This project depends on maintaining these boundaries clearly.

The context repository should summarize truth, not silently replace it.

---

## Intended Continuity Outcome

The project is being operated so that a long-running chat can end without destroying continuity.

The desired restart behavior is:

1. a meaningful session ends
2. important outcomes are persisted to the correct repository
3. the context repository captures current state and handoff guidance
4. a new chat begins later
5. the new chat reads the updated repositories
6. the new chat reconstructs current state and continues useful work

The goal is that **project continuity depends on repository state, not fragile conversational memory**.

---

## Current Working Assumptions

List the assumptions that currently shape the project and workflow.

- authoritative implementation truth belongs in the source repository
- authoritative published documentation belongs in the docs repository
- the context repository exists to improve restart quality and reduce rediscovery work
- meaningful work sessions should end with state capture
- a new chat should reconstruct state from repos before proposing or executing fresh work
- drift between repos is expected occasionally and should be surfaced, not hidden

Add project-specific assumptions below:

- 
- 
- 
- 

---

## Primary Work Domains

List the major categories of project work.

Examples:
- architecture
- implementation
- documentation
- repo operating model
- continuity workflow
- sync/drift detection
- planning and prioritization

Project-specific work domains:

- 
- 
- 
- 
- 

This section should help a new chat understand the overall shape of the work.

---

## Primary Repositories and Their Roles

### Source repository
- **Role:** canonical implementation truth
- **Typical contents:** code, tests, contracts, technical architecture truth, engineering runbooks
- **Questions it answers:** what the system really does, what is implemented, what contracts and boundaries are authoritative

### Docs repository
- **Role:** canonical docs publishing layer
- **Typical contents:** Astro/Starlight docs, tutorials, explanations, reference docs, audience-facing navigation and structure
- **Questions it answers:** how the system is explained to readers, how docs are organized and published

### Context repository
- **Role:** canonical continuity and handoff layer
- **Typical contents:** current phase, priorities, active work, handoff packet, recent changes, system summaries, sync/drift tracking, bootstrap prompts
- **Questions it answers:** what is happening now, what changed recently, what comes next, how a new chat should restart

---

## Current Strategic Goal

State the project’s current strategic focus at a high level.

Examples:
- establish the operating system for clean inter-chat continuity
- finalize pre-implementation documentation before coding
- transition from planning to implementation
- align docs structure with implementation reality
- define and execute the next production-ready slice

[insert current strategic goal]

---

## Current Phase Context

Summarize the broader context for the current phase.

Questions this section should answer:
- Why is the project in this phase?
- What is the phase trying to produce?
- What would count as meaningful progress right now?
- What would be premature right now?

[insert phase context summary]

For exact current-phase tracking, see:
- `CURRENT/CURRENT_PHASE.md`

---

## Relationship Between Stable Context and Current State

This file describes relatively durable project context.

For faster-changing state, use:

- `CURRENT/HANDOFF_PACKET.md` for immediate cross-session continuity
- `CURRENT/CURRENT_PRIORITIES.md` for ordered importance
- `CURRENT/ACTIVE_WORK.md` for the exact current slice
- `CURRENT/RECENT_CHANGES.md` for recent movement
- `CURRENT/BLOCKERS.md` for active impediments
- `CURRENT/NEXT_ACTIONS.md` for immediate executable steps

A new chat should use this file for orientation, then move into `CURRENT/*` files for operational state.

---

## Key Constraints

List major constraints that shape the project.

Constraints may include:
- architecture boundaries
- source-of-truth rules
- continuity requirements
- sequencing constraints
- tooling constraints
- documentation constraints
- workflow discipline requirements

Project constraints:

- 
- 
- 
- 
- 

If these are especially important or invariant, also capture them in:
- `SYSTEM/SYSTEM_INVARIANTS.md`

---

## Key Risks at the Project-Context Level

List high-level risks that affect the project beyond one session or one task.

Examples:
- context repo becoming bloated or stale
- authoritative decisions not being promoted
- docs drifting from implementation truth
- source repo and continuity repo diverging
- restart quality degrading because session-end capture is skipped

Project-level context risks:

- 
- 
- 
- 

This file should not duplicate the more immediate risk tracking in current-state files, but it should surface durable risk patterns.

---

## Success Criteria for the Overall Operating Model

This project context model is working if:

- a fresh chat can reconstruct state quickly
- implementation truth is easy to locate
- documentation truth is easy to locate
- the continuity layer remains high-signal
- meaningful session outcomes are persisted
- repo authority boundaries stay clear
- drift is visible and manageable
- next-step reasoning does not depend on rereading old conversations

Add project-specific success criteria below:

- 
- 
- 

---

## What a New Chat Must Understand Quickly

A fresh chat should leave this file understanding:

- what the project is
- why the project exists
- how the repo model works
- where authority lives
- what the continuity system is trying to achieve
- what kinds of work dominate the project
- what constraints and risks matter at a high level

If this file does not provide that, it needs revision.

---

## What This File Should Not Try to Do

This file should not:

- track minute-by-minute session status
- replace the handoff packet
- replace current priorities
- replace active-work tracking
- duplicate full source-repo architecture documents
- duplicate the docs site
- become a dumping ground for every idea ever discussed

Its job is durable orientation, not exhaustive history.

---

## Notes for the Next Chat

Use this section for any durable orientation notes that future chats should keep in mind.

Examples:
- how to interpret the three-repo model correctly
- what misconception to avoid about the context repo
- what kind of work is often attempted too early
- what aspect of the project most needs disciplined handling

- 
- 
- 
- 

---

## Update Guidance

Update this file when:

- the project’s fundamental purpose changes
- the operating model changes materially
- repository roles change materially
- the continuity strategy changes materially
- the project’s macro-state changes enough that this overview becomes misleading
- high-level constraints or risks change materially

Do not update this file for minor session churn.

It should change less often than the `CURRENT/*` files.

---

## Maintenance Standard

This file should always be:

- durable
- high-signal
- accurate
- broad but not bloated
- aligned with authoritative repo truth
- useful to humans and LLMs
- strong enough to orient a fresh chat quickly

If this file becomes stale, new chats will reconstruct the wrong macro-context even if session-level artifacts are current.