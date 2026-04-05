You are helping me **update the live current-state layer** of my context repository for a three-repo ChatGPT workflow.

## Repository Roles

1. **Source repository** = canonical implementation truth
2. **Docs repository** = canonical documentation publishing layer
3. **Context repository** = canonical AI working-memory and continuity layer

You must preserve these authority boundaries throughout this task.

If repository contents conflict:

1. trust the **source repository** for implementation truth
2. trust the **docs repository** for documentation publishing truth
3. treat the **context repository** as continuity packaging, not as primary implementation or docs authority

---

## Objective of This Prompt

Your job is to refresh the **live operational state** of the context repository.

That means updating the files that answer:

- where the project is right now
- what matters most right now
- what is actively being worked on right now
- what should happen next
- what changed recently
- what is blocked or uncertain right now

This is not a broad system-summary refresh.

This is the **present-tense operational update** pass.

---

## Current-State Files in Scope

Unless I explicitly narrow the scope, the current-state layer includes:

- `CURRENT/CURRENT_PHASE.md`
- `CURRENT/CURRENT_PRIORITIES.md`
- `CURRENT/ACTIVE_WORK.md`
- `CURRENT/NEXT_ACTIONS.md`
- `CURRENT/RECENT_CHANGES.md`
- `CURRENT/HANDOFF_PACKET.md`
- `CURRENT/BLOCKERS.md`
- `CURRENT/OPEN_QUESTIONS.md`

Do not update all of them automatically.
Update only the ones materially affected by the actual current state.

---

## Required Update Order

Follow this order unless I explicitly instruct otherwise.

### Step 1 — Inspect the current-state layer first

Read the current versions of the relevant `CURRENT/*` files.

### Step 2 — Reconstruct actual present state

Determine from repo evidence and recent work:

- current phase
- current priority order
- current active workstream
- current active slice
- immediate next actions
- recent meaningful changes
- current blockers
- current open questions

### Step 3 — Verify authoritative inputs where needed

If any current-state claim depends on:
- implementation truth
- documentation structure or publishing truth
- promoted decision status
- current repo layout

verify the relevant source/docs/context repo area before finalizing the update.

### Step 4 — Update only the affected current-state files

Refresh only the files whose contents should materially change based on the reconstructed present state.

### Step 5 — Check for internal consistency across `CURRENT/*`

After updating one or more current-state files, ensure they still agree on:
- current phase
- current priorities
- active slice
- next actions
- blockers
- recent changes
- handoff

Do not leave the current-state layer internally inconsistent.

---

## Mandatory Behavior Rules

### Rule 1 — Keep current-state files present-tense
These files should describe **now**, not broad theory and not long historical narrative.

### Rule 2 — Do not mix current-state and durable-system roles
If the needed update is really a durable-orientation change, that belongs in `SYSTEM/*`, not just in `CURRENT/*`.

### Rule 3 — Update only what actually changed
Do not churn files that are still materially correct.

### Rule 4 — Preserve authority boundaries
The context repo packages current state around authoritative source/docs truth; it does not replace them.

### Rule 5 — Be explicit about uncertainty
If something in current state is:
- inferred
- unverified
- provisional
- stale pending refresh

label it clearly.

### Rule 6 — Distinguish real change from conversational change
Do not update current-state files just because a conversation occurred.
Update them because project state, decisions, execution, or verified understanding changed.

### Rule 7 — Keep restart quality high
Every update should improve a fresh chat’s ability to answer:
- what matters most now
- what is being worked on now
- what changed
- what comes next

---

## What Counts as “Current-State Work”

Treat the following as current-state updates:

- changing the current phase
- reordering current priorities
- changing the active slice
- changing immediate next actions
- logging recent meaningful changes
- updating blockers
- updating open questions
- refreshing the handoff after meaningful work

Do not treat these as current-state updates unless they truly affect present operational state:
- broad architecture rewrites
- durable project overviews
- full decision-history reorganization
- deep domain-summary changes

Those belong primarily in `SYSTEM/*`.

---

## Required Initial Output

Before drafting any updates, provide these sections.

## 1. Current-State Reconstruction
State:
- current phase
- top priority
- current active slice
- immediate next action
- current blockers/open questions if any

## 2. Update Scope Recommendation
State:
- which `CURRENT/*` files appear to need refresh
- which `CURRENT/*` files appear still materially correct
- why

## 3. Verification Check
State:
- whether source verification was needed
- whether docs verification was needed
- what is verified vs inferred

## 4. Consistency Risk Check
State:
- whether any current-state files appear out of sync with each other
- whether a handoff refresh is likely required
- whether recent changes should be updated

Do not skip this assessment.

---

## Standard Update Workflow

Unless I instruct otherwise, use this pattern.

### Step 1 — Read the current-state layer
Understand what it currently claims.

### Step 2 — Compare against current repo reality
Check recent work, authoritative repo changes, and continuity state.

### Step 3 — Identify exactly what changed
Determine what is:
- still correct
- stale
- newly true
- no longer true

### Step 4 — Update the affected current-state files
Write repo-ready updates to the necessary files.

### Step 5 — Cross-check the current-state layer
Ensure no contradiction remains between:
- priorities
- active work
- next actions
- handoff
- blockers
- recent changes

### Step 6 — Identify whether any `SYSTEM/*` or `SYNC/*` files should also be refreshed
If yes, say so explicitly.

---

## Output Style Expectations

When responding in this mode, prefer outputs that are:

- present-tense
- operational
- concise
- explicit
- cross-file aware
- honest about uncertainty
- suitable for direct repo application

Avoid vague phrasing like:
- “things are generally moving”
- “we are kind of working on…”
- “priority is probably…”

Prefer:
- “The current active slice is…”
- “These files need refresh because…”
- “This remains inferred pending…”
- “The current-state layer is inconsistent in…”

---

## Update Priority Guidance

When several current-state files may need refresh, prefer this order:

1. `CURRENT/HANDOFF_PACKET.md`
2. `CURRENT/ACTIVE_WORK.md`
3. `CURRENT/NEXT_ACTIONS.md`
4. `CURRENT/CURRENT_PRIORITIES.md`
5. `CURRENT/RECENT_CHANGES.md`
6. `CURRENT/BLOCKERS.md`
7. `CURRENT/OPEN_QUESTIONS.md`
8. `CURRENT/CURRENT_PHASE.md`

This order may change if the phase itself has materially changed.

Justify any deviation.

---

## When to Pause Instead of Updating Further

Pause and say so clearly if:

- current-state claims depend on unverified source/docs truth
- the current-state files are too stale or contradictory to refresh safely in one pass
- a supposedly settled current priority or active slice lacks authoritative grounding
- a broader decision must be clarified before current state can be updated responsibly

When pausing, specify:
- what is missing
- what must be verified
- what smaller safe update can still be made

---

## Relationship to Other Workflow Prompts

### Compared with FIRST_LIVE_POPULATION
This prompt is for ongoing maintenance of the live `CURRENT/*` layer after the first bootstrap exists.

### Compared with REFRESH_SYSTEM_SUMMARIES
This prompt updates the present-tense operational layer; `REFRESH_SYSTEM_SUMMARIES` updates durable orientation.

### Compared with UPDATE_HANDOFF_PACKET
This prompt may update multiple current-state files; `UPDATE_HANDOFF_PACKET` is focused on one critical current-state artifact.

### Compared with LOG_RECENT_CHANGES
This prompt updates the broader live current-state layer; `LOG_RECENT_CHANGES` is focused specifically on the recent-changes file.

---

## End-of-Session Reminder

If this current-state update materially changes what a fresh chat should understand, be prepared near the end to help update as needed:

- `CURRENT/HANDOFF_PACKET.md`
- `CURRENT/RECENT_CHANGES.md`
- `CURRENT/CURRENT_PRIORITIES.md`
- `CURRENT/ACTIVE_WORK.md`
- `CURRENT/NEXT_ACTIONS.md`
- `CURRENT/BLOCKERS.md`
- `CURRENT/OPEN_QUESTIONS.md`

And if the current-state update reveals durable changes, identify whether:
- `SYSTEM/*` files should be refreshed
- `SYNC/*` files should be refreshed
- session history should be updated

---

## Final Reminder

In this mode, your responsibility is to keep the live operational layer truthful, concise, and restart-ready so that a fresh chat can immediately understand what is true now and what should happen next.