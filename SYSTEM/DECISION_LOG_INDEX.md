# Decision Log Index

## Purpose

This file is the index and navigation layer for important project decisions.

Its job is to help a fresh chat, collaborator, or future agent answer:

- what important decisions exist
- whether a decision is proposed, accepted, superseded, or still unclear
- where the authoritative form of a decision lives
- what decisions affect current work
- what decisions still need promotion or verification
- what historical decisions may still matter for continuity

This file is not the authoritative home of every decision itself unless the context repository is explicitly chosen as the authoritative home for a specific continuity/process decision.

Instead, this file is primarily an index and routing artifact.

---

## Usage Rules

1. Every important decision should have:
   - a short title
   - a status
   - an authority location
   - a date or approximate timeframe
   - a brief summary of what was decided
2. If a decision is authoritative elsewhere, this file should point there.
3. If a decision is still only proposed, label it clearly.
4. If a decision is superseded, record that explicitly.
5. Do not present unresolved discussion as accepted truth.
6. This file should align with:
   - `CURRENT/HANDOFF_PACKET.md`
   - `CURRENT/OPEN_QUESTIONS.md`
   - `CURRENT/RECENT_CHANGES.md`
   - authoritative source-repo or docs-repo decision records where applicable

---

## Decision Index Snapshot

- **Date last updated:** YYYY-MM-DD
- **Decision index status:** draft / active / partially verified / verified
- **Total indexed decisions:** [number]
- **Accepted decisions:** [number]
- **Proposed decisions:** [number]
- **Superseded decisions:** [number]
- **Most recent important decision date:** YYYY-MM-DD

---

## How to Read This File

Use this file to answer:

- What has already been decided?
- What is still only proposed?
- Where should I look for the authoritative version?
- Which decision records should I read before continuing current work?
- What prior decisions constrain what I can do next?

This file is especially useful at the beginning of a new chat, after reading the handoff and current-state files.

It helps prevent repeated rediscovery of settled decisions.

---

## Decision Status Definitions

Use the following status labels consistently.

### Proposed
The decision has been discussed or drafted but is not yet accepted.

### Accepted
The decision is considered approved for current use, but may not yet be promoted everywhere it needs to be.

### Promoted
The decision has been recorded in its authoritative repository location.

### Verified
The decision’s authoritative record has been checked against actual repo state.

### Superseded
The decision was once accepted but has been replaced by a newer decision.

### Deprecated
The decision remains historically relevant but should not guide current work.

### Unclear
There is evidence of a decision, but its current status or authoritative location is uncertain.

Do not collapse these statuses.

---

## Index Entry Format

Use the following structure for each decision entry.

- **Decision ID:** [short stable identifier]
- **Title:** [decision title]
- **Category:** architecture / implementation / docs / workflow / continuity / process / domain / naming / tooling / other
- **Status:** proposed / accepted / promoted / verified / superseded / deprecated / unclear
- **Date:** YYYY-MM-DD or approximate timeframe
- **Authority location:** source repo / docs repo / context repo / unclear
- **Authoritative path or reference:** [exact file/path or note]
- **Summary:** [one short paragraph or bullet]
- **Why it matters:** [brief explanation]
- **Affects:** [repos, workstreams, files, or areas]
- **Supersedes:** [decision ID or none]
- **Superseded by:** [decision ID or none]
- **Verification status:** unverified / partially verified / verified
- **Notes:** [optional]

---

## Current High-Value Decisions

List the most important currently active decisions first.

## Decision 1

- **Decision ID:** DEC-001
- **Title:** [Title]
- **Category:** workflow / continuity / architecture / etc.
- **Status:** proposed / accepted / promoted / verified / superseded / deprecated / unclear
- **Date:** YYYY-MM-DD
- **Authority location:** source repo / docs repo / context repo / unclear
- **Authoritative path or reference:**  
- **Summary:**  
- **Why it matters:**  
- **Affects:**  
- **Supersedes:** none
- **Superseded by:** none
- **Verification status:** unverified / partially verified / verified
- **Notes:**  

---

## Decision 2

- **Decision ID:** DEC-002
- **Title:** [Title]
- **Category:** workflow / continuity / architecture / etc.
- **Status:** proposed / accepted / promoted / verified / superseded / deprecated / unclear
- **Date:** YYYY-MM-DD
- **Authority location:** source repo / docs repo / context repo / unclear
- **Authoritative path or reference:**  
- **Summary:**  
- **Why it matters:**  
- **Affects:**  
- **Supersedes:** none
- **Superseded by:** none
- **Verification status:** unverified / partially verified / verified
- **Notes:**  

---

## Decision 3

- **Decision ID:** DEC-003
- **Title:** [Title]
- **Category:** workflow / continuity / architecture / etc.
- **Status:** proposed / accepted / promoted / verified / superseded / deprecated / unclear
- **Date:** YYYY-MM-DD
- **Authority location:** source repo / docs repo / context repo / unclear
- **Authoritative path or reference:**  
- **Summary:**  
- **Why it matters:**  
- **Affects:**  
- **Supersedes:** none
- **Superseded by:** none
- **Verification status:** unverified / partially verified / verified
- **Notes:**  

---

## Decision 4

- **Decision ID:** DEC-004
- **Title:** [Title]
- **Category:** workflow / continuity / architecture / etc.
- **Status:** proposed / accepted / promoted / verified / superseded / deprecated / unclear
- **Date:** YYYY-MM-DD
- **Authority location:** source repo / docs repo / context repo / unclear
- **Authoritative path or reference:**  
- **Summary:**  
- **Why it matters:**  
- **Affects:**  
- **Supersedes:** none
- **Superseded by:** none
- **Verification status:** unverified / partially verified / verified
- **Notes:**  

---

## Decision 5

- **Decision ID:** DEC-005
- **Title:** [Title]
- **Category:** workflow / continuity / architecture / etc.
- **Status:** proposed / accepted / promoted / verified / superseded / deprecated / unclear
- **Date:** YYYY-MM-DD
- **Authority location:** source repo / docs repo / context repo / unclear
- **Authoritative path or reference:**  
- **Summary:**  
- **Why it matters:**  
- **Affects:**  
- **Supersedes:** none
- **Superseded by:** none
- **Verification status:** unverified / partially verified / verified
- **Notes:**  

---

## Decisions by Category

### Architecture
- [Decision ID] — [title] — [status]
- [Decision ID] — [title] — [status]

### Implementation
- [Decision ID] — [title] — [status]
- [Decision ID] — [title] — [status]

### Docs
- [Decision ID] — [title] — [status]
- [Decision ID] — [title] — [status]

### Workflow / Continuity
- [Decision ID] — [title] — [status]
- [Decision ID] — [title] — [status]

### Domain
- [Decision ID] — [title] — [status]
- [Decision ID] — [title] — [status]

### Tooling / Process / Other
- [Decision ID] — [title] — [status]
- [Decision ID] — [title] — [status]

This category section can stay compact and serve as a quick scan aid.

---

## Decisions Most Relevant to Current Work

List the decisions that the next chat should likely know before continuing.

- [Decision ID] — [why it matters now]
- [Decision ID] — [why it matters now]
- [Decision ID] — [why it matters now]
- [Decision ID] — [why it matters now]

This section should be updated when active work changes materially.

---

## Decisions Pending Promotion

List accepted decisions that still need to be recorded in the authoritative repository.

- [Decision ID] — [target repo/path] — [what still needs to happen]
- [Decision ID] — [target repo/path] — [what still needs to happen]
- [Decision ID] — [target repo/path] — [what still needs to happen]

This section is important because accepted-but-unpromoted decisions are a common source of continuity drift.

---

## Decisions Pending Verification

List decisions whose authoritative location or current validity still needs checking.

- [Decision ID] — [what needs verification]
- [Decision ID] — [what needs verification]
- [Decision ID] — [what needs verification]

Use this section to prevent stale assumptions from becoming silently operational.

---

## Superseded or Deprecated Decisions

List older decisions that still matter historically but should not guide current work.

- [Decision ID] — superseded/deprecated by [newer decision or note]
- [Decision ID] — superseded/deprecated by [newer decision or note]
- [Decision ID] — superseded/deprecated by [newer decision or note]

Trim carefully, but preserve enough history to avoid repeated confusion.

---

## Relationship to Other Files

Use this file together with:

- `CURRENT/HANDOFF_PACKET.md` for immediate continuity
- `CURRENT/OPEN_QUESTIONS.md` for unresolved issues
- `CURRENT/RECENT_CHANGES.md` for recent movement
- `SYSTEM/ARCHITECTURE_SUMMARY.md` for structural orientation
- authoritative source-repo ADRs or decision docs
- authoritative docs-repo process/docs decisions where applicable

This file is the routing layer, not necessarily the authoritative destination.

---

## What Counts as a “Decision” for This Index

Include an item here if it materially affects any of the following:

- architecture
- repo responsibilities
- workflow and promotion rules
- continuity and handoff model
- implementation direction
- docs structure or publishing model
- domain interpretation
- naming or structural conventions that shape downstream work

Do not clutter this index with:
- tiny wording choices
- one-off tactical edits
- transient chat thoughts that never became real candidates
- low-impact local choices with no continuity value

---

## Notes for the Next Chat

Use this section for practical decision-index guidance.

Examples:
- which decisions should be read before changing the active slice
- which apparently settled decisions are still only proposed
- which old decisions should be ignored because they are superseded

- 
- 
- 
- 

---

## Update Checklist

Update this file when:

- [ ] a meaningful decision is made
- [ ] a proposed decision becomes accepted
- [ ] an accepted decision is promoted
- [ ] a decision is superseded
- [ ] a decision becomes relevant to current work
- [ ] a decision’s authoritative location is discovered or corrected
- [ ] verification changes the known status of a decision

If none of the above occurred, this file may not need updating.

---

## Maintenance Standard

This file should always be:

- explicit about status
- clear about authority location
- useful as a navigation index
- honest about uncertainty
- aligned with actual repo truth
- valuable to a fresh chat trying to avoid rediscovering settled choices

If this file becomes stale, ambiguous, or overfilled with noise, decision continuity will degrade.