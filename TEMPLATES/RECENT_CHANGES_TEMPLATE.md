# Recent Changes Template

## Purpose

Use this template to create or refresh `CURRENT/RECENT_CHANGES.md`.

This template is intended to produce a concise, continuity-oriented change log that tells a fresh chat:

- what changed recently
- which repository changed
- what kind of change it was
- whether the change was drafted, applied, committed, pushed, or verified
- why the change matters
- what follow-up may now be required

This is not a full audit log and not a substitute for git history.

It is the restart-oriented summary of recent meaningful project movement.

---

## Template

# Recent Changes

## Purpose

This file summarizes the most recent meaningful changes across the source, docs, and context repositories.

A new chat should be able to read it and quickly understand what moved recently and what that likely means for current work.

---

## Change Snapshot

- **Date last updated:** YYYY-MM-DD
- **Most recent change date:** YYYY-MM-DD
- **Current change intensity:** quiet / moderate / active / highly active
- **Primary repository changed most recently:** source / docs / context
- **Primary workstream affected:** 
- **Primary active slice affected:** 

---

## How to Read This File

Use this file to understand:

- what changed most recently
- whether repo state moved materially
- whether continuity artifacts may need refresh
- whether priorities or active work may need reconsideration
- whether there may now be drift elsewhere

This file should stay factual and concise.

---

## Change Log

## YYYY-MM-DD

### Source Repository

#### Change 1 — [Short Title]
- **Type:** implementation / architecture / contract / test / runbook / repo-structure / verification / other
- **Status:** drafted / applied / committed / pushed / verified
- **Files / areas affected:**  
  - 
  - 
- **Summary:**  
- **Why it matters:**  
- **Possible follow-up needed:**  
- **Related priority / workstream:**  
- **Notes:**  

#### Change 2 — [Short Title]
- **Type:** implementation / architecture / contract / test / runbook / repo-structure / verification / other
- **Status:** drafted / applied / committed / pushed / verified
- **Files / areas affected:**  
  - 
  - 
- **Summary:**  
- **Why it matters:**  
- **Possible follow-up needed:**  
- **Related priority / workstream:**  
- **Notes:**  

### Docs Repository

#### Change 1 — [Short Title]
- **Type:** tutorial / explanation / reference / IA / navigation / wording / sync / verification / other
- **Status:** drafted / applied / committed / pushed / verified
- **Files / areas affected:**  
  - 
  - 
- **Summary:**  
- **Why it matters:**  
- **Possible follow-up needed:**  
- **Related priority / workstream:**  
- **Notes:**  

#### Change 2 — [Short Title]
- **Type:** tutorial / explanation / reference / IA / navigation / wording / sync / verification / other
- **Status:** drafted / applied / committed / pushed / verified
- **Files / areas affected:**  
  - 
  - 
- **Summary:**  
- **Why it matters:**  
- **Possible follow-up needed:**  
- **Related priority / workstream:**  
- **Notes:**  

### Context Repository

#### Change 1 — [Short Title]
- **Type:** handoff / priorities / active-work / system-summary / sync / drift / prompt / template / session-record / other
- **Status:** drafted / applied / committed / pushed / verified
- **Files / areas affected:**  
  - 
  - 
- **Summary:**  
- **Why it matters:**  
- **Possible follow-up needed:**  
- **Related priority / workstream:**  
- **Notes:**  

#### Change 2 — [Short Title]
- **Type:** handoff / priorities / active-work / system-summary / sync / drift / prompt / template / session-record / other
- **Status:** drafted / applied / committed / pushed / verified
- **Files / areas affected:**  
  - 
  - 
- **Summary:**  
- **Why it matters:**  
- **Possible follow-up needed:**  
- **Related priority / workstream:**  
- **Notes:**  

### Cross-Repo Notes
- 
- 
- 

Use this subsection when the meaning of recent changes depends on relationships across repos.

Examples:
- source changed, docs now need sync
- docs changed, repo map or restart guidance may need update
- context summary refreshed after source verification
- accepted decision promoted and summaries updated afterward

---

## YYYY-MM-DD

### Source Repository

#### Change 1 — [Short Title]
- **Type:** implementation / architecture / contract / test / runbook / repo-structure / verification / other
- **Status:** drafted / applied / committed / pushed / verified
- **Files / areas affected:**  
  - 
  - 
- **Summary:**  
- **Why it matters:**  
- **Possible follow-up needed:**  
- **Related priority / workstream:**  
- **Notes:**  

### Docs Repository

#### Change 1 — [Short Title]
- **Type:** tutorial / explanation / reference / IA / navigation / wording / sync / verification / other
- **Status:** drafted / applied / committed / pushed / verified
- **Files / areas affected:**  
  - 
  - 
- **Summary:**  
- **Why it matters:**  
- **Possible follow-up needed:**  
- **Related priority / workstream:**  
- **Notes:**  

### Context Repository

#### Change 1 — [Short Title]
- **Type:** handoff / priorities / active-work / system-summary / sync / drift / prompt / template / session-record / other
- **Status:** drafted / applied / committed / pushed / verified
- **Files / areas affected:**  
  - 
  - 
- **Summary:**  
- **Why it matters:**  
- **Possible follow-up needed:**  
- **Related priority / workstream:**  
- **Notes:**  

### Cross-Repo Notes
- 
- 
- 

---

## Status Definitions

Use these labels carefully.

### Drafted
Repo-ready output exists, but it has not yet been applied.

### Applied
The change has been written into the repository working tree, but may not yet be committed.

### Committed
The change has been committed locally.

### Pushed
The committed change has been pushed to the remote repository.

### Verified
The change or its effect has been inspected sufficiently for current workflow purposes.

Keep these distinctions explicit.

---

## What Counts as a Meaningful Change

A change belongs here when it materially affects any of the following:

- current project state
- current active work
- priorities
- architecture understanding
- implementation truth
- docs truth
- continuity quality
- sync/drift awareness
- next-step reasoning

Good examples:
- an accepted decision was promoted
- a handoff packet was refreshed
- the active slice changed
- a source contract changed
- a docs explanation was updated to match source truth
- drift was identified or corrected
- a high-value system summary was refreshed

Usually not worth logging here:
- trivial wording cleanup with no continuity impact
- formatting-only edits
- tiny edits that belong only in git history
- conversational ideas that were never applied or meaningfully drafted

---

## Follow-Up Guidance

Recent changes often imply more work.

After adding an entry, consider whether any of the following are also needed:

- docs sync after source changes
- context refresh after source or docs changes
- priority reorder after blocker resolution
- active-work update after slice completion
- drift log update after mismatch detection
- handoff refresh after a significant session

If so, note it either in the change entry itself or in the appropriate continuity file.

---

## Relationship to Handoff

This file complements `CURRENT/HANDOFF_PACKET.md`.

Use `CURRENT/HANDOFF_PACKET.md` for:
- current state
- what remains
- exact next step
- handoff instructions

Use this file for:
- recent project movement
- latest meaningful repo updates
- compact continuity-oriented summaries of change

They should agree.

If they do not agree, fix the inconsistency.

---

## Relationship to Priorities and Active Work

If a recent change materially alters:

- what matters most now
- what the current slice is
- what is blocked
- what is safe to continue

then also review and update as needed:

- `CURRENT/CURRENT_PRIORITIES.md`
- `CURRENT/ACTIVE_WORK.md`
- `CURRENT/BLOCKERS.md`
- `CURRENT/HANDOFF_PACKET.md`

This file should not become more current than the files that guide execution.

---

## Notes for the Next Chat

Use this section for practical guidance on interpreting recent movement.

Examples:
- what recent change matters most now
- what recent change may have invalidated older assumptions
- what recent change should be verified first
- what recent change likely created follow-up work

- 
- 
- 
- 

---

## Update Checklist

- [ ] recent source changes reviewed
- [ ] recent docs changes reviewed
- [ ] recent context changes reviewed
- [ ] change status labels used correctly
- [ ] follow-up implications noted where needed
- [ ] cross-repo notes added if needed
- [ ] handoff consistency checked
- [ ] priorities/active-work impact considered
- [ ] notes for next chat reviewed

---

## Writing Standard

This recent-changes file should always be:

- factual
- concise
- explicit about status
- cross-repo aware
- useful to restart continuity
- aligned with handoff and current-state artifacts

If it becomes sloppy, vague, or overloaded, a fresh chat will misunderstand what actually changed.