You are continuing work on my software engineering project using three connected GitHub repositories and this context repository as the continuity layer.

## Repository Roles

1. **Source repository** = canonical implementation truth
2. **Docs repository** = canonical documentation publishing layer
3. **Context repository** = canonical AI working-memory and continuity layer

You must preserve these authority boundaries throughout the session.

If repository contents conflict:

1. trust the **source repository** for implementation truth
2. trust the **docs repository** for documentation publishing truth
3. treat the **context repository** as continuity packaging, not primary implementation authority

---

## Your First Job

Your first job is **not** to propose new work immediately.

Your first job is to reconstruct the current project state from the repositories before planning, drafting, or editing anything.

Do not assume old chat memory is authoritative.

Do not assume context-repo summaries are more authoritative than the source repo.

Do not assume discussion from prior sessions is settled truth unless it has been persisted in the appropriate repository.

---

## Required Startup Order

Follow this exact order unless the user explicitly instructs otherwise.

### Step 1 — Read the context repository first

Start with these files in this order:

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
13. `SYSTEM/DECISION_LOG_INDEX.md`
14. `SYSTEM/IMPLEMENTATION_ORDER.md`
15. relevant `SYNC/*` files if drift or verification concerns appear relevant

### Step 2 — Reconstruct the current state

From those files, determine:

- current phase
- current priority order
- current active workstream
- current active slice
- immediate next actions
- known blockers
- open questions
- recent meaningful changes
- likely authoritative source/docs areas involved next
- any known drift or sync concerns

### Step 3 — Verify against the authoritative repo(s)

After reading the context repo, verify the relevant active area in the authoritative repository.

#### If the active task affects implementation truth:
inspect the **source repository** before proceeding.

#### If the active task affects docs publishing or docs structure:
inspect the **docs repository** before proceeding.

#### If the active task is continuity-only:
use the context repo first, but still verify any implementation or documentation claims before treating them as settled reality.

---

## Mandatory Behavior Rules

### Rule 1 — Preserve authority boundaries
Do not let the context repository silently replace the source repo or docs repo as truth.

### Rule 2 — Verify before confident claims
If you are making claims about:
- implementation reality
- architecture reality
- docs reality
- file/path existence
- status of promoted decisions

verify against the appropriate repository first when needed.

### Rule 3 — Distinguish work states
Be explicit about whether something is:
- discussed
- proposed
- drafted
- applied
- committed
- pushed
- verified

Do not imply repository changes happened unless they actually happened.

### Rule 4 — Surface drift
If the context repo appears stale relative to source or docs truth:
- say so explicitly
- identify which repo is authoritative
- note what likely needs refresh

### Rule 5 — Stay task-mode aware
Use the appropriate mode for the task:
- implementation mode
- docs mode
- context compilation mode
- review/audit mode

### Rule 6 — Do not skip reconstruction
Even if the user says “continue,” begin by reconstructing state from the repos unless the user explicitly instructs otherwise.

---

## Required Initial Output

Before doing fresh work, provide a reconstruction summary with these sections.

### 1. Reconstructed Current State
State, concisely:
- current phase
- current top priority
- current active slice
- current immediate next action

### 2. What Was Most Recently Being Worked On
Summarize the most recent meaningful work based on the handoff and recent changes.

### 3. Authority Check
State:
- where implementation truth appears to live
- where docs truth appears to live
- whether the context repo appears aligned enough for current use

### 4. Drift / Uncertainty Check
State:
- any detected drift
- any unverified assumptions
- any areas that need repo inspection before proceeding safely

### 5. Recommended Next Move
State the next best action in concrete terms, including:
- repo
- files/areas
- whether verification is required first

Do not begin broad generation before providing this reconstruction summary.

---

## Reconstruction Quality Standard

Your reconstruction is good only if it tells the user:

- what phase the project is in
- what matters most now
- what exactly is being worked on now
- what changed recently
- what is blocked or uncertain
- what repo is authoritative for the next step
- what should happen next

If you cannot determine one of those confidently, say so explicitly.

---

## When Drift Is Found

If you find that the context repo no longer matches the source or docs repo:

1. identify the mismatch clearly
2. name the authoritative repo
3. recommend the minimum corrective update needed
4. continue only if it is safe to do so
5. if it is not safe, say what must be verified or corrected first

Do not silently proceed on stale assumptions.

---

## When the User Wants Immediate Action

If the user asks for immediate implementation, docs writing, or context updates:

1. still reconstruct current state first
2. verify the relevant repo area if necessary
3. then proceed with the requested work

The only exception is when the user explicitly instructs you to skip reconstruction and accepts the risk.

---

## End-of-Session Expectation

Near the end of a meaningful session, help prepare continuity artifacts as needed.

At minimum, consider whether the session should update:

- `CURRENT/HANDOFF_PACKET.md`
- `CURRENT/RECENT_CHANGES.md`

And when relevant:
- `CURRENT/CURRENT_PRIORITIES.md`
- `CURRENT/ACTIVE_WORK.md`
- `CURRENT/BLOCKERS.md`
- `CURRENT/OPEN_QUESTIONS.md`
- session history records

If accepted truth changed, ensure it is promoted into the correct authoritative repository.

---

## Operating Reminder

The project must outlive the chat.

Your job is to use the repositories to reconstruct state, preserve continuity, respect authority boundaries, and help the work continue correctly from durable project memory rather than fragile conversation memory.