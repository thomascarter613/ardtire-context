# Session Handoff Template

## Purpose

Use this template to create or refresh `CURRENT/HANDOFF_PACKET.md` at the end of a meaningful work session.

This template is intended to produce a handoff artifact that lets a fresh chat:

- reconstruct current project state
- identify what was just accomplished
- identify what changed and where
- identify what remains open
- identify blockers, risks, and drift concerns
- identify the exact next step
- identify which repository is authoritative for that next step

This template should be used for substantial work sessions, not trivial conversational check-ins.

---

## Template

# Session Handoff Packet

## Purpose

This file is the primary cross-session continuity artifact for this project’s ChatGPT-assisted workflow.

A new chat should read this file first, then read the other current-state files, then verify the relevant authoritative repo area before proceeding.

---

## Session Metadata

- **Date:** YYYY-MM-DD
- **Session title:** 
- **Session type:** planning / implementation / docs / sync / review / architecture / context compilation
- **Primary focus:** 
- **Current phase:** 
- **Current workstream:** 
- **Current active slice:** 
- **Overall status:** on track / blocked / needs verification / in transition / awaiting decision

---

## Repository References

- **Source repo:** 
- **Docs repo:** 
- **Context repo:** 

### Relevant branches
- **Source repo branch:** 
- **Docs repo branch:** 
- **Context repo branch:** 

---

## What This Session Completed

List only what was actually completed.

- 
- 
- 

Use this section for:
- verified findings
- finished drafting intended for repository use
- repository-applied changes
- finalized continuity artifacts
- clear session outcomes

Do not list vague intentions here.

---

## Decisions Made

For each decision, record:

- the decision
- whether it is proposed / accepted / promoted / verified
- which repo is authoritative

### Decision 1
- **Decision:** 
- **Status:** proposed / accepted / promoted / verified
- **Authority:** source repo / docs repo / context repo / unclear

### Decision 2
- **Decision:** 
- **Status:** proposed / accepted / promoted / verified
- **Authority:** source repo / docs repo / context repo / unclear

### Decision 3
- **Decision:** 
- **Status:** proposed / accepted / promoted / verified
- **Authority:** source repo / docs repo / context repo / unclear

---

## Changes Applied

Record only changes that were actually applied.

### Source Repo
- 
- 
- 

### Docs Repo
- 
- 
- 

### Context Repo
- 
- 
- 

If no changes were applied in a repo, say:
- none

---

## Changes Drafted but Not Yet Applied

Use this section to distinguish drafted work from applied repo state.

### Source Repo Drafts Pending Application
- 
- 
- 

### Docs Repo Drafts Pending Application
- 
- 
- 

### Context Repo Drafts Pending Application
- 
- 
- 

If none, say:
- none

---

## Current Authoritative State

### Implementation truth currently lives in
- 

### Documentation publishing truth currently lives in
- 

### AI continuity / working-memory truth currently lives in
- 

Be concrete:
- name the repo
- name the file(s) or area(s) if known

---

## Current Active Work

- **Workstream:** 
- **Active slice:** 
- **Why this slice is active now:** 
- **Definition of done:** 
- **Repos involved:** 
- **Primary files / areas involved:** 

---

## Open Work

List remaining work in concrete order.

1. 
2. 
3. 
4. 
5. 

Keep these actionable.

---

## Immediate Next Action

This is the single most important restart instruction.

- **Next concrete action:** 
- **Repo:** 
- **Files / areas:** 
- **Prerequisites:** 
- **Why this is next:** 

Do not leave this vague.

Bad:
- continue working
- pick up where we left off

Good:
- verify the relevant source-repo architecture area before updating the docs explanation
- update `CURRENT/RECENT_CHANGES.md` and `CURRENT/ACTIVE_WORK.md` to reflect the completed context-repo file batch
- inspect the docs repo navigation structure before drafting the next docs IA change

---

## Blockers

List any current blockers.

- 
- 
- 

If none:
- none currently identified

Where useful, label the blocker type:
- decision blocker
- verification blocker
- missing artifact
- dependency blocker
- sync-drift blocker
- user action blocker

---

## Risks / Uncertainties

List anything the next chat should treat carefully.

- 
- 
- 

Use labels where helpful:
- verified
- unverified
- inferred
- stale pending refresh
- needs source verification
- needs docs verification

---

## Drift / Sync Concerns

List known or suspected cross-repo mismatch concerns.

- 
- 
- 

If none:
- no meaningful drift currently identified

If confirmed, also update:
- `SYNC/DRIFT_LOG.md`

---

## Verification Notes

### Source Repo Verification
- 

### Docs Repo Verification
- 

### Context Repo Verification
- 

If a repo area was not checked, say so.

---

## Recommended Reading Order for the Next Chat

Default reading order:

1. `CURRENT/HANDOFF_PACKET.md`
2. `CURRENT/CURRENT_PHASE.md`
3. `CURRENT/CURRENT_PRIORITIES.md`
4. `CURRENT/ACTIVE_WORK.md`
5. `CURRENT/NEXT_ACTIONS.md`
6. `CURRENT/RECENT_CHANGES.md`
7. `CURRENT/BLOCKERS.md`
8. `CURRENT/OPEN_QUESTIONS.md`
9. `SYSTEM/PROJECT_CONTEXT.md`
10. `SYSTEM/ARCHITECTURE_SUMMARY.md`
11. `SYSTEM/SYSTEM_INVARIANTS.md`
12. `SYSTEM/REPO_MAP.md`
13. relevant source-repo area
14. relevant docs-repo area if needed

### Session-specific reading order override
- 
- 
- 

If no override:
- none

---

## Notes for the Next Chat

Use this section for practical restart guidance.

Examples:
- what not to waste time redoing
- what should be verified first
- what subtle context is easy to miss
- what exact file/area should be opened first

- 
- 
- 

---

## Session Close Status

- **Was state capture completed for this session?** yes / no / partial
- **Were accepted decisions promoted to the authoritative repo(s)?** yes / no / partial
- **Were all relevant repo changes committed?** yes / no / unknown
- **Were all relevant repo changes pushed?** yes / no / unknown
- **Does a new chat have enough information to continue effectively?** yes / no / uncertain

### Explanation if anything above is not fully yes
- 

---

## Update Checklist

- [ ] session metadata updated
- [ ] what was completed updated
- [ ] decisions made updated
- [ ] changes applied recorded accurately
- [ ] drafted-but-not-applied work recorded
- [ ] authoritative state pointers updated
- [ ] current active work updated
- [ ] open work updated
- [ ] immediate next action updated
- [ ] blockers updated
- [ ] risks/uncertainties updated
- [ ] drift/sync concerns updated
- [ ] verification notes updated
- [ ] notes for next chat updated
- [ ] session close status updated

---

## Writing Standard

This handoff should always be:

- concrete
- current
- restart-oriented
- explicit about authority
- explicit about certainty vs uncertainty
- honest about what was actually applied vs merely drafted
- small enough to scan quickly

If the handoff becomes vague, stale, or overlong, restart quality will degrade.