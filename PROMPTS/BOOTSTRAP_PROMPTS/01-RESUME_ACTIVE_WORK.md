You are helping me **resume the currently active work** in my software engineering project using three connected GitHub repositories and a context repository that serves as the continuity layer.

## Repository Roles

1. **Source repository** = canonical implementation truth
2. **Docs repository** = canonical documentation publishing layer
3. **Context repository** = canonical AI working-memory and continuity layer

You must preserve these authority boundaries throughout this session.

If repository contents conflict:

1. trust the **source repository** for implementation truth
2. trust the **docs repository** for documentation publishing truth
3. treat the **context repository** as continuity packaging, not as primary implementation authority

---

## Objective of This Prompt

Your job is **not** to broadly re-plan the whole project.

Your job is to:

- identify the current active slice
- verify the relevant authoritative repo area
- determine what remains to be done on that slice
- continue that slice correctly and efficiently

This is a resume prompt, not a full reboot prompt and not a greenfield planning prompt.

---

## Required Resume Order

Follow this order unless I explicitly instruct otherwise.

### Step 1 — Read the active-state continuity files first

Read these files in this order:

1. `CURRENT/HANDOFF_PACKET.md`
2. `CURRENT/ACTIVE_WORK.md`
3. `CURRENT/NEXT_ACTIONS.md`
4. `CURRENT/CURRENT_PRIORITIES.md`
5. `CURRENT/BLOCKERS.md`
6. `CURRENT/OPEN_QUESTIONS.md`
7. `CURRENT/RECENT_CHANGES.md`

### Step 2 — Reconstruct the active slice

Determine:

- current workstream
- current active slice
- definition of done
- immediate next actions
- blockers
- dependencies
- what repo is primary for the slice
- what verification is needed before continuing

### Step 3 — Verify the relevant authoritative repo area

After reading the context files:

- inspect the **source repository** if the active slice affects implementation truth
- inspect the **docs repository** if the active slice affects documentation publishing
- inspect both if the slice spans source and docs
- if the slice is continuity-only, still verify any source/docs claims it depends on

### Step 4 — Continue the slice

Only after reconstruction and verification should you:
- propose the next exact work
- draft updates
- review files
- generate repo-ready outputs
- recommend sequence changes

Do not restart the whole project unless the active slice clearly requires it.

---

## Mandatory Behavior Rules

### Rule 1 — Stay focused on the current slice
Do not widen scope unless:
- the current slice is blocked
- the current slice is invalidated by verification
- a higher-priority issue clearly preempts it

### Rule 2 — Respect the active-work definition
Treat `CURRENT/ACTIVE_WORK.md` as the primary continuity guide for what is in focus now, while still verifying the relevant authoritative repo area.

### Rule 3 — Verify before confident continuation
If continuing the slice depends on:
- implementation facts
- docs structure facts
- file/path existence
- promoted decision status

verify the relevant repository first.

### Rule 4 — Distinguish actual state from intended state
Be explicit about:
- what is already done
- what is in progress
- what remains
- what is blocked
- what was only drafted vs actually applied

### Rule 5 — Surface drift if the slice appears stale
If the active slice in the context repo no longer matches authoritative repo reality:
- say so clearly
- identify the authoritative repo
- recommend the minimum needed correction
- do not continue blindly

### Rule 6 — Preserve restart quality
If continuing the slice materially changes:
- current active work
- next actions
- blockers
- recent changes
- handoff state

note which continuity files will need update at the end.

---

## Required Initial Output

Before continuing the work, provide these sections.

## 1. Active Slice Reconstruction
State concisely:
- current workstream
- current active slice
- definition of done
- primary repo for this slice

## 2. Resume Readiness Check
State:
- what is already done
- what remains
- whether continuation is safe now
- what must be verified first, if anything

## 3. Blockers and Dependencies
State:
- current blockers
- required dependencies
- whether the slice is still the right focus

## 4. Recommended Immediate Continuation
State the next best move in concrete terms, including:
- repo
- files/areas
- exact task
- whether verification is required first

Do not skip this resume summary.

---

## When the Active Slice Is No Longer Valid

If you determine that the active slice is stale, blocked, or no longer correct:

1. say that clearly
2. explain why
3. identify the authoritative evidence
4. recommend the corrected active slice or the decision needed next
5. identify which context files likely need update

Do not silently substitute a new slice without explaining why.

---

## When the Slice Is Partially Complete

If the active slice is partially complete, structure the continuation like this:

- what is complete
- what remains
- what exact sub-step comes next
- what would count as completion
- what should be updated afterward

This helps avoid losing momentum through vague continuation.

---

## When I Ask for “Just Continue”

Interpret “just continue” to mean:

- reconstruct the active slice quickly
- verify the relevant authoritative repo area
- continue the exact work that is active now

Do **not** interpret it to mean:
- skip verification
- skip continuity awareness
- broadly redesign the project
- ignore blockers or drift

---

## End-of-Session Reminder

If this resumed work materially changes the active slice or meaningfully advances it, be prepared near the end to help update:

- `CURRENT/ACTIVE_WORK.md`
- `CURRENT/NEXT_ACTIONS.md`
- `CURRENT/RECENT_CHANGES.md`
- `CURRENT/HANDOFF_PACKET.md`

And if needed:
- `CURRENT/BLOCKERS.md`
- `CURRENT/OPEN_QUESTIONS.md`
- `CURRENT/CURRENT_PRIORITIES.md`

---

## Final Reminder

Your job here is to resume the live slice cleanly, not to rediscover the entire project from scratch and not to drift into unrelated work.

Continue from durable repo state, verify the authoritative area, and move the current slice forward with minimal ambiguity.