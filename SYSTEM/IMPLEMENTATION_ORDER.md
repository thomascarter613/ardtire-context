# Implementation Order

## Purpose

This file defines the recommended order in which meaningful project work should be implemented, established, or finalized.

Its job is to answer:

- what should be done first, second, and later
- why the order matters
- what dependencies drive sequencing
- what must exist before later work is safe or efficient
- what should explicitly not be implemented too early
- what a fresh chat should treat as the next major execution path

This file is broader and more durable than `CURRENT/NEXT_ACTIONS.md`, but more execution-oriented than a pure architectural summary.

It should express the recommended implementation and establishment sequence for the project as it currently stands.

---

## Usage Rules

1. Use this file for major sequencing guidance, not minute-by-minute action tracking.
2. Keep the sequence dependency-aware.
3. Update this file when the recommended order changes materially.
4. Do not confuse:
   - implementation order
   - current active slice
   - full backlog
   - long-term wish list
5. This file should align with:
   - `CURRENT/CURRENT_PHASE.md`
   - `CURRENT/CURRENT_PRIORITIES.md`
   - `CURRENT/ACTIVE_WORK.md`
   - `SYSTEM/ARCHITECTURE_SUMMARY.md`
   - authoritative source and docs repo reality

---

## Sequencing Snapshot

- **Date last updated:** YYYY-MM-DD
- **Implementation-order status:** draft / active / partially verified / verified
- **Current recommended stage:** [name]
- **Current sequencing confidence:** low / medium / high
- **Primary sequencing driver:** dependencies / risk reduction / truth-establishment / continuity / implementation-readiness
- **Last materially reviewed:** YYYY-MM-DD

---

## How to Read This File

Use this file when the question is:

- what order should the project be worked in?
- what must exist before later work is safe?
- what should be established first to reduce rework?
- what is the right macro-sequence after current session continuity is understood?

This file is especially useful when:
- resuming after a long pause
- deciding whether work is premature
- checking whether current priorities are sequenced correctly
- preventing downstream implementation from outrunning upstream clarity

It is not a full project plan and not a substitute for current-state execution files.

---

## Sequencing Principles

The implementation order should follow these principles.

### Principle 1 — Establish truth before expanding derivatives
Primary truth should be established before downstream summaries, docs, or derived artifacts depend on it.

### Principle 2 — Resolve ambiguity before building on top of it
Work that reduces structural uncertainty should generally precede work that assumes the structure is settled.

### Principle 3 — Prefer enabling work over polish
Work that unlocks or stabilizes future work should generally outrank polish, convenience, or presentational refinement.

### Principle 4 — Preserve continuity while building
The continuity system should remain strong enough that progress is not trapped inside a single chat session.

### Principle 5 — Follow real dependencies
If later work depends on earlier decisions, artifacts, or verification, the sequence should reflect that explicitly.

---

## Recommended Major Order

## Stage 1 — Establish Operating Boundaries

- **Purpose:** define the repo roles, authority model, continuity model, and promotion rules clearly enough that future work does not drift
- **Why this comes first:** without clear boundaries, later implementation, docs work, and context maintenance will accumulate ambiguity and rework
- **Typical outputs:**  
  - repo-role definitions  
  - continuity workflow rules  
  - source/docs/context authority boundaries  
  - handoff and bootstrap operating model  
- **Repos involved:** context primarily; source/docs as needed for alignment
- **Exit criteria:**  
  - [ ] authority boundaries are explicit  
  - [ ] continuity workflow is defined  
  - [ ] restart process is defined  
  - [ ] context repo structure exists and is usable  

---

## Stage 2 — Establish Durable Context Infrastructure

- **Purpose:** create and stabilize the context repo files, templates, prompts, and state-capture artifacts required for clean inter-chat continuity
- **Why this comes now:** the continuity system should exist before heavy project generation accelerates, or future work will be harder to resume cleanly
- **Typical outputs:**  
  - `CURRENT/*` files  
  - `SYSTEM/*` files  
  - `SYNC/*` files  
  - templates  
  - bootstrap prompts  
  - session structure  
- **Repos involved:** context primarily
- **Exit criteria:**  
  - [ ] the context repo file set exists  
  - [ ] handoff and restart artifacts are usable  
  - [ ] current-state and system-summary distinction is clear  
  - [ ] a new chat can reconstruct state from repo artifacts  

---

## Stage 3 — Verify and Map Authoritative Repo Reality

- **Purpose:** verify the actual current structure and authoritative areas of the source repo and docs repo
- **Why this comes now:** continuity artifacts and future planning are safer once they reflect real repository structure rather than inferred structure
- **Typical outputs:**  
  - verified repo map  
  - verified authority references  
  - drift notes where needed  
  - known high-value areas identified  
- **Repos involved:** source, docs, context
- **Exit criteria:**  
  - [ ] source repo major areas are verified  
  - [ ] docs repo major areas are verified  
  - [ ] repo map is materially accurate  
  - [ ] major drift or uncertainty is surfaced  

---

## Stage 4 — Consolidate Domain, Architecture, and Decision Context

- **Purpose:** ensure the most important domain, architecture, and decision summaries are aligned with authoritative truth
- **Why this comes now:** later implementation and docs work depend on a correct understanding of the system and its governing decisions
- **Typical outputs:**  
  - domain summary  
  - architecture summary  
  - decision log index  
  - invariant set  
  - clarified current phase and priorities  
- **Repos involved:** context primarily, source/docs for verification
- **Exit criteria:**  
  - [ ] domain framing is coherent  
  - [ ] architecture summary reflects reality closely enough for current work  
  - [ ] important decisions are indexed  
  - [ ] invariants are explicit  
  - [ ] current priorities and active work are phase-aligned  

---

## Stage 5 — Define the Next Executable Source-Truth Slice

- **Purpose:** identify the next concrete implementation or source-truth slice that should be worked on
- **Why this comes now:** once continuity and orientation are strong enough, the project needs a clearly bounded execution target
- **Typical outputs:**  
  - implementation slice definition  
  - dependency-aware next actions  
  - relevant repo areas identified  
  - prerequisite verification list  
- **Repos involved:** source primarily, context for planning/handoff, docs if impacts exist
- **Exit criteria:**  
  - [ ] the next slice is explicit  
  - [ ] definition of done is clear  
  - [ ] relevant repos/files are identified  
  - [ ] blockers and prerequisites are known  

---

## Stage 6 — Execute and Promote Truth

- **Purpose:** perform real implementation, documentation, or architecture-promoting work in the authoritative repositories
- **Why this comes here:** the project now has enough continuity and orientation to make execution safer and more durable
- **Typical outputs:**  
  - source repo changes  
  - docs repo changes  
  - promoted decisions  
  - verified updates  
  - context refresh after execution  
- **Repos involved:** source and/or docs primarily, context secondarily
- **Exit criteria:**  
  - [ ] authoritative changes are applied where they belong  
  - [ ] continuity artifacts are refreshed  
  - [ ] recent changes are recorded  
  - [ ] next actions are updated  

---

## Stage 7 — Sync, Verify, and Reduce Drift

- **Purpose:** ensure changes across repos remain aligned and continuity artifacts stay trustworthy
- **Why this comes repeatedly:** multi-repo workflows naturally accumulate drift unless sync is treated as first-class work
- **Typical outputs:**  
  - drift log updates  
  - sync status updates  
  - corrected summaries  
  - verified handoff state  
- **Repos involved:** all repos
- **Exit criteria:**  
  - [ ] major drift is surfaced  
  - [ ] stale summaries are corrected  
  - [ ] active work and priorities still match repo reality  
  - [ ] a new chat can restart cleanly  

---

## Current Recommended Stage

- **Current stage:** [insert current stage]
- **Why this is the current stage:**  
- **What must be completed before advancing:**  
- **What would be premature right now:**  

This section should align with `CURRENT/CURRENT_PHASE.md` and `CURRENT/CURRENT_PRIORITIES.md`.

---

## Detailed Ordering Guidance

This section explains how to think about sequencing at a finer level.

### Do earlier when the work:
- establishes authority
- reduces ambiguity
- unlocks later work
- prevents cross-repo drift
- improves restart quality
- defines clear next execution slices
- creates authoritative truth other work depends on

### Do later when the work:
- depends on unsettled structure
- assumes unverified implementation truth
- is primarily polish
- can safely wait without damaging momentum
- belongs to a later phase
- would likely be redone after upstream clarification

---

## Common Premature Moves to Avoid

List work that often looks tempting but should not usually happen too early.

- implementing downstream details before architecture or repo truth is verified
- writing polished docs against unverified source truth
- expanding context summaries before confirming actual repo reality
- treating discussed decisions as if they were promoted
- starting broad new workstreams before the active slice is truly complete
- letting the context repo grow faster than its operational usefulness

Add project-specific premature moves below:

- 
- 
- 
- 

---

## Dependency Patterns

Summarize common sequencing dependencies.

### Pattern 1 — Truth before docs
Source truth should generally be verified or established before docs prose depends on it.

### Pattern 2 — Boundaries before scale
Repo roles, authority, and continuity boundaries should be settled before scaling the amount of generated material.

### Pattern 3 — Active slice before adjacent expansion
The current slice should usually be finished or intentionally paused before neighboring work expands the focus.

### Pattern 4 — Promotion before summary
Accepted truth should be promoted to the authoritative repo before summaries elsewhere treat it as settled.

### Pattern 5 — Verification before confident continuation
If repo reality may have changed, verify first rather than building on stale assumptions.

---

## Relationship to Current Priorities

Explain how this implementation order should inform current priorities.

Questions this section should answer:
- Are current priorities in the right sequence?
- Is anything being worked too early?
- What priority likely follows after the current one?
- What priority should not be pulled forward yet?

[insert explanation]

---

## Relationship to Active Work

Explain how the current active slice fits into the recommended implementation order.

- **Current active slice:**  
- **Which stage it belongs to:**  
- **Why it belongs there:**  
- **What should likely follow after it:**  

This section helps a new chat confirm that the active slice is sequenced appropriately.

---

## Relationship to Phase

Explain how the recommended implementation order relates to the current project phase.

Questions this section should answer:
- What stage(s) fit the current phase?
- What stage(s) belong to a later phase?
- What would count as correct progress within this phase?

[insert explanation]

---

## Reordering Triggers

The recommended implementation order should be reconsidered when:

- major repo truth changes
- the project enters a new phase
- a major blocker appears or is removed
- a previously assumed dependency proves false
- continuity quality becomes weak enough that earlier-stage stabilization is needed
- source/docs/context responsibilities change materially
- the project’s main execution target changes materially

Do not reorder casually for minor churn.

---

## What a New Chat Should Do With This File

A fresh chat should use this file to:

1. understand the intended macro-sequence
2. check whether current work is happening in the right order
3. identify whether work is premature
4. connect current actions to a larger staged execution path

This file should reduce “what should come before what?” confusion.

---

## What This File Should Not Try to Do

This file should not:

- replace `CURRENT/NEXT_ACTIONS.md`
- replace `CURRENT/ACTIVE_WORK.md`
- become a full project plan with every task
- become a speculative backlog
- encode every tiny dependency in the project
- freeze the project into a rigid sequence when reality changes

Its purpose is staged ordering guidance.

---

## Notes for the Next Chat

Use this section for practical sequencing guidance.

Examples:
- which stage is easiest to skip incorrectly
- what work often gets pulled forward too soon
- what needs verification before advancing to the next stage

- 
- 
- 
- 

---

## Update Checklist

Update this file when:

- [ ] the recommended macro-order changed materially
- [ ] a new stage became necessary
- [ ] a stage is complete enough that the “current stage” changed
- [ ] dependencies changed the right sequence
- [ ] current work appears out of order and needs correction
- [ ] a new chat would benefit from a corrected staged view

If none of the above occurred, this file may not need updating.

---

## Maintenance Standard

This file should always be:

- dependency-aware
- stage-oriented
- aligned with current priorities and phase
- explicit about what is premature
- useful to humans and LLMs
- strong enough to prevent major sequencing mistakes

If this file becomes vague or stale, the project will start doing the right work in the wrong order.