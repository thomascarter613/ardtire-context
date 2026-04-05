# Active Work Template

## Purpose

Use this template to create or refresh `CURRENT/ACTIVE_WORK.md`.

This template is intended to produce a sharply defined active-work artifact that tells a fresh chat:

- what is being worked on right now
- why it is being worked on right now
- what “done” means for the current slice
- what repos, files, or areas are involved
- what blockers, dependencies, or risks apply
- what the next executable steps are

This is not a backlog template and not a broad roadmap template.

It is for the **single current primary slice of work**.

---

## Template

# Active Work

## Purpose

This file defines the exact work slice actively in focus right now.

A new chat should be able to read it and know what the project is actually doing at the moment, without confusing current execution with general priorities or broad future plans.

---

## Active Work Snapshot

- **Date last updated:** YYYY-MM-DD
- **Current workstream:** 
- **Current slice:** 
- **Status:** not started / in progress / partially complete / blocked / needs verification / ready to execute
- **Priority level:** top priority / priority 2 / priority 3 / etc.
- **Current phase:** 
- **Mode:** planning / implementation / docs / context compilation / review / sync
- **Parallel work allowed:** no / yes / limited

---

## Plain-Language Summary

Describe the active work in one short paragraph.

Answer:
- what is being worked on
- what outcome is sought
- why this is the right focus now

[insert concise summary]

---

## Current Workstream

- **Workstream name:** 
- **Workstream objective:** 
- **Why this workstream matters now:** 
- **Why this workstream is active instead of alternatives:** 

This section gives enough context to make the slice intelligible.

---

## Current Slice

- **Slice title:** 
- **Exact objective:** 
- **Why this exact slice is active now:** 
- **Definition of done:** 
- **Expected artifact(s) or outcome(s):** 
- **Primary repository:** source / docs / context
- **Other involved repositories:** 
- **Primary files / directories / areas involved:** 
- **Required verification before or during execution:** 
- **Dependencies:** 
- **Blockers:** 
- **Risk level:** low / medium / high
- **Complexity level:** low / medium / high

The slice should be specific enough that a fresh chat can begin useful work immediately.

---

## Current Slice Boundaries

### In scope
- 
- 
- 
- 

### Out of scope
- 
- 
- 
- 

Use this section to prevent scope creep.

---

## Why This Slice Is Active Now

Explain why this slice is the right immediate focus.

Questions to answer:
- What does it unlock?
- What dependency does it satisfy?
- What risk does it reduce?
- Why is it more important than adjacent work?

[insert explanation]

---

## Definition of Done

Use concrete completion criteria.

- [ ] 
- [ ] 
- [ ] 
- [ ] 
- [ ] 

Avoid vague definitions like:
- made progress
- talked it through
- mostly handled

---

## Current State of Work

### Already completed
- 
- 
- 

### In progress
- 
- 
- 

### Not yet done
- 
- 
- 

### Needs verification
- 
- 
- 

This section helps the next chat understand whether to continue, verify, revise, or restart.

---

## Repositories and Areas Involved

### Source Repository
- **Relevant status:** 
- **Relevant files/areas:** 
- **Expected action in this slice:** 

### Docs Repository
- **Relevant status:** 
- **Relevant files/areas:** 
- **Expected action in this slice:** 

### Context Repository
- **Relevant status:** 
- **Relevant files/areas:** 
- **Expected action in this slice:** 

If a repository is not involved, say so explicitly.

---

## Immediate Next Actions

1. 
2. 
3. 
4. 
5. 

These should be ordered and executable.

---

## Stop Conditions

List conditions that should pause or stop the slice.

- 
- 
- 
- 

Examples:
- authoritative repo verification contradicts the current assumption
- the slice becomes too large and needs decomposition
- a higher-priority blocker emerges
- drift makes continuation unsafe

---

## Dependencies

### Upstream dependencies
- 
- 
- 

### Internal dependencies
- 
- 
- 

### Downstream dependencies
- 
- 
- 

This section improves restart and sequencing clarity.

---

## Blockers

- 
- 
- 

If none:
- none currently identified

Where useful, label blocker type:
- decision blocker
- verification blocker
- missing file/update
- dependency blocker
- user action blocker
- sync-drift blocker

---

## Risks and Cautions

- 
- 
- 

Use labels where helpful:
- verified
- unverified
- inferred
- stale pending refresh

This section should tell the next chat what to be careful about.

---

## Relationship to Current Priorities

- **Serves priority #:** 
- **Priority title:** 
- **Why this slice supports that priority:** 
- **What likely follows after this slice:** 

This should make the slice’s role in the priority stack obvious.

---

## Relationship to Current Phase

- **Current phase:** 
- **Why this slice belongs in the phase:** 
- **What phase objective it advances:** 
- **What phase-completion criterion it supports, if any:** 

This prevents out-of-phase execution.

---

## Parallel Work Notes

- **Parallel work allowed:** yes / no / limited
- **Allowed parallel items:** 
- **Why parallelism is safe or necessary:** 
- **What must remain primary:** 

If no parallel work is allowed, say so explicitly and why.

---

## What the Next Chat Should Do First

- **First action for the next chat:** 
- **Repository to inspect first:** 
- **File(s) or area(s) to inspect first:** 
- **What to verify before proceeding:** 
- **What not to waste time redoing:** 

This section should be immediately usable.

---

## What Is Not Active Right Now

List nearby work that may look related but is not the current active slice.

- 
- 
- 
- 

This helps prevent accidental scope expansion.

---

## Completion Handoff Notes

- **What file(s) should likely be updated next:** 
- **What repo truth may need promotion next:** 
- **What likely becomes the next active slice:** 
- **What should be captured in the handoff packet:** 

This section makes slice-to-slice transitions cleaner.

---

## Update Checklist

- [ ] active work snapshot reviewed
- [ ] current slice reviewed
- [ ] boundaries reviewed
- [ ] definition of done reviewed
- [ ] current state reviewed
- [ ] repos/files involved reviewed
- [ ] next actions reviewed
- [ ] blockers and risks reviewed
- [ ] priorities relationship reviewed
- [ ] phase relationship reviewed
- [ ] next-chat first step reviewed

---

## Writing Standard

This active-work file should always be:

- highly concrete
- current
- narrowly scoped
- aligned with priorities
- aligned with the current phase
- explicit about boundaries
- explicit about next actions
- small enough to scan quickly

If it becomes broad, vague, or stale, execution quality will degrade quickly.