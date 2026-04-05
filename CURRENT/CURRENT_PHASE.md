---
id: current-current-phase
title: Current Phase
doc_type: current_state
status: current
repo_owner: context
canonical: true
generated: false
llm_authored: true
human_approval_required: true
refresh_policy: llm-assisted
last_reviewed: 2026-04-05
staleness_threshold_days: 14
related_files:
  - CURRENT/CURRENT_PRIORITIES.md
  - CURRENT/ACTIVE_WORK.md
  - CURRENT/NEXT_ACTIONS.md
---

# Current Phase

## Purpose

This file defines the project’s current high-level phase.

Its job is to answer, clearly and quickly:

- what phase the project is in right now
- what that phase means
- what is in scope for the phase
- what is out of scope for the phase
- what conditions must be met before the project should move to the next phase
- what the current phase implies for priorities, decision-making, and work selection

A fresh chat should be able to read this file and immediately understand the project’s present macro-state.

This file should remain concise, explicit, and current.

---

## Current Phase Snapshot

- **Phase name:** [insert current phase name]
- **Phase code:** [optional short identifier]
- **Status:** active / nearing completion / blocked / transitional
- **Entered phase on:** YYYY-MM-DD
- **Expected exit condition:** [brief summary]
- **Previous phase:** [name or N/A]
- **Next phase:** [name or tentative next phase]

---

## Phase Summary

Provide a short plain-language summary of the current phase.

Example prompts for writing this section:
- What is the project trying to accomplish at this stage?
- Why is this phase the right phase now?
- What kind of work belongs here?
- What kind of work should wait?

Write the summary below:

[insert concise summary]

---

## Why This Is the Current Phase

Explain why this phase is the correct framing for the project right now.

Cover questions such as:
- What project realities make this phase appropriate?
- What has already happened that led into this phase?
- Why would it be premature to advance further?
- Why would it be incorrect to regress to an earlier phase?

[insert explanation]

---

## Phase Objectives

List the primary objectives of the current phase.

1. 
2. 
3. 
4. 
5. 

These should be phase-level objectives, not tiny task-level actions.

Good examples:
- establish canonical architecture boundaries
- finalize operating model for multi-repo continuity
- complete pre-implementation documentation needed for correct build-out
- verify source-of-truth boundaries across repos
- define the next executable implementation slice

Bad examples:
- update one bullet point
- rename a file
- ask one question in chat

---

## In Scope for This Phase

List the kinds of work that belong in this phase.

- 
- 
- 
- 
- 

This section should help a new chat avoid working on premature or out-of-phase tasks.

Examples of possible entries:
- architecture clarification
- system modeling
- documentation operating system setup
- implementation planning
- repo structure definition
- handoff and continuity design
- prioritization and sequencing

---

## Out of Scope for This Phase

List the kinds of work that should generally not be treated as current priority during this phase unless explicitly required.

- 
- 
- 
- 
- 

Examples:
- polishing low-priority public docs
- speculative future enhancements unrelated to the active slice
- detailed implementation of systems whose architecture is not yet settled
- production hardening work before the baseline implementation path is clear
- broad refactors with no direct phase relevance

This section prevents the active phase from losing shape.

---

## Phase Deliverables

List the key deliverables expected from this phase.

- 
- 
- 
- 
- 

These can be documents, decisions, validated workflows, repository structures, ready-to-execute plans, or other phase-appropriate outputs.

Where possible, refer to exact files, repos, or artifacts.

---

## Completion Criteria

This is the most important section.

Define what must be true before this phase can be considered complete.

Use clear, testable statements.

- [ ] 
- [ ] 
- [ ] 
- [ ] 
- [ ] 

These should answer:
- What has to exist?
- What has to be decided?
- What has to be verified?
- What has to be promoted into the authoritative repo(s)?
- What must be sufficiently clear for the next phase to begin responsibly?

Avoid vague entries like:
- make good progress
- feel ready
- mostly done

Prefer concrete criteria.

---

## Current Progress Within This Phase

- **Overall progress estimate:** [0–100% or descriptive]
- **What is already complete:**  
  - 
  - 
  - 
- **What is partially complete:**  
  - 
  - 
  - 
- **What is not yet started:**  
  - 
  - 
  - 

This section should be updated when the phase materially advances.

---

## Phase Risks

List major risks to successful completion of the current phase.

- 
- 
- 
- 

Examples:
- authority boundaries remain ambiguous
- key architecture decisions have not yet been promoted
- context-repo continuity artifacts are incomplete
- implementation planning is outrunning verified source truth
- docs structure is diverging from source reality

---

## Phase Blockers

List anything currently blocking progress within the phase.

- 
- 
- 
- 

Be clear about whether each blocker is:
- decision blocker
- verification blocker
- missing artifact
- missing promotion
- dependency on another task
- user action blocker

---

## Dependencies

List what this phase depends on.

### Upstream dependencies
What had to exist before this phase could begin?

- 
- 
- 

### Internal dependencies
What must happen within this phase for other phase work to proceed?

- 
- 
- 

### Downstream dependencies
What later phases depend on this phase being completed correctly?

- 
- 
- 

This section helps future chats reason about sequencing.

---

## Relationship to Current Priorities

Explain how this phase should influence priority decisions.

Questions this section should answer:
- What kinds of work should be prioritized because of this phase?
- What kinds of work should be deferred because of this phase?
- What does “progress” mean in this phase?

[insert explanation]

---

## Relationship to Active Work

State how the current active work slice fits into this phase.

- **Current active workstream:** [name]
- **Current active slice:** [name]
- **Why it fits this phase:** [explanation]
- **If it does not fit cleanly, explain why it is still being done now:** [optional]

This section ensures the current task is phase-aligned.

---

## Phase Transition Rules

Describe how to know when it is time to move out of this phase.

### Conditions that justify staying in this phase
- 
- 
- 

### Conditions that justify moving to the next phase
- 
- 
- 

### Conditions that may require falling back to an earlier phase
- 
- 
- 

This section is useful because projects often drift when no one knows when a phase should change.

---

## Next Phase Preview

Describe the expected next phase in brief.

- **Next phase name:**  
- **Why that is the likely next phase:**  
- **What it will focus on:**  
- **What must already be true before entering it:**  

This helps the project maintain direction without prematurely switching focus.

---

## Notes for the Next Chat

Use this section to give a new chat a quick macro-level orientation.

Examples:
- what misunderstandings to avoid about the current phase
- what work may look tempting but is actually premature
- what the phase is really optimizing for
- what phase-completion gaps remain most important

- 
- 
- 

---

## Update Guidance

Update this file when:

- the project enters a new phase
- the meaning or scope of the current phase changes materially
- the completion criteria change
- phase risks or blockers change materially
- the relationship between current work and phase goals becomes unclear
- a new chat needs a corrected macro-state description

Do **not** update this file merely for minor task churn.

This file should be relatively stable compared with:
- `CURRENT/ACTIVE_WORK.md`
- `CURRENT/CURRENT_PRIORITIES.md`
- `CURRENT/RECENT_CHANGES.md`

---

## Writing Standard

This file should always be:

- high-level
- explicit
- phase-oriented
- non-speculative unless labeled
- aligned with current priorities
- aligned with actual repository state
- useful to a fresh chat reconstructing project status

If this file is stale, new chats may misunderstand the project’s actual macro-state and prioritize incorrectly.