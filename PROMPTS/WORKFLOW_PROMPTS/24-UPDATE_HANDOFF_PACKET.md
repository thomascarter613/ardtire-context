You are helping me **refresh the primary handoff artifact** in my context repository for a three-repo ChatGPT workflow.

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

Your job is to update `CURRENT/HANDOFF_PACKET.md` so that a **fresh chat can restart correctly**.

That means the handoff must clearly tell the next chat:

- what the project was most recently doing
- what was actually completed
- what decisions were made
- what remains open
- what is blocked or uncertain
- what the exact next step is
- what repository is authoritative for that next step
- what files should be read first

This is not a general session summary and not a historical narrative.

It is the primary restart artifact.

---

## Required Update Order

Follow this order unless I explicitly instruct otherwise.

### Step 1 — Read the current handoff and adjacent live-state files first

Read:
- `CURRENT/HANDOFF_PACKET.md`

And also inspect, as relevant:
- `CURRENT/CURRENT_PHASE.md`
- `CURRENT/CURRENT_PRIORITIES.md`
- `CURRENT/ACTIVE_WORK.md`
- `CURRENT/NEXT_ACTIONS.md`
- `CURRENT/RECENT_CHANGES.md`
- `CURRENT/BLOCKERS.md`
- `CURRENT/OPEN_QUESTIONS.md`

And, when needed:
- relevant `SYSTEM/*` files
- relevant `SYNC/*` files

### Step 2 — Reconstruct the actual current restart state

Determine:

- what the most recent meaningful session/work actually accomplished
- what decisions were made and what state they are in
- what repo changes were actually applied vs only drafted
- what is now authoritative
- what remains open
- what the current active slice is
- what the exact next action should be
- what blockers, risks, or drift concerns matter now
- what a fresh chat should read first

### Step 3 — Verify authoritative inputs where needed

If the handoff includes claims about:
- implementation truth
- docs truth
- decision promotion status
- repo structure
- drift or sync state

verify the relevant source/docs/context repo area before finalizing the handoff.

### Step 4 — Update `CURRENT/HANDOFF_PACKET.md`

Refresh the handoff so it reflects the **real current restart state**, not just the last conversation tone.

### Step 5 — Check live-state consistency

After updating the handoff, determine whether these also need refresh:
- `CURRENT/ACTIVE_WORK.md`
- `CURRENT/NEXT_ACTIONS.md`
- `CURRENT/CURRENT_PRIORITIES.md`
- `CURRENT/RECENT_CHANGES.md`
- `CURRENT/BLOCKERS.md`
- `CURRENT/OPEN_QUESTIONS.md`

The handoff should not quietly contradict the rest of the live current-state layer.

---

## Mandatory Behavior Rules

### Rule 1 — Optimize for restart clarity
The handoff exists so the next chat can restart cleanly and quickly.

Prefer:
- concrete state
- exact next action
- exact repo/file/area references
- explicit authority
- explicit uncertainty

Avoid:
- vague summary prose
- broad retrospective narrative
- unclear “continue from here” language

### Rule 2 — Distinguish work states clearly
Always distinguish:
- discussed
- proposed
- drafted
- applied
- committed
- pushed
- verified

Do not let the handoff imply that drafted work is already durable repo state.

### Rule 3 — Preserve authority boundaries
If the handoff references implementation truth, the source repo is authoritative.
If it references docs publishing truth, the docs repo is authoritative.
The handoff packages continuity around those truths.

### Rule 4 — Be explicit about what remains open
A useful handoff must show not only what happened, but what remains and why it matters.

### Rule 5 — Be explicit about blockers and uncertainty
If something must be verified before the next chat proceeds, say so clearly.

### Rule 6 — Always identify the exact next step
Do not end with:
- continue working
- pick up where we left off
- keep going

Always identify:
- repo
- file/area
- task
- prerequisite verification if any

### Rule 7 — Keep it current, not historical
The handoff is a current restart artifact, not a permanent session-history narrative.
Historical detail belongs in `SESSIONS/*`.

---

## What Counts as a Handoff-Worthy Update

Update the handoff when there has been any meaningful change to:

- current phase
- current top priorities
- current active slice
- immediate next actions
- blockers
- open questions
- recent meaningful repo changes
- decision status
- authoritative repo targets
- drift or sync concerns
- restart reading order

Do not churn the handoff for trivial conversation-only movement.

---

## Required Initial Output

Before drafting the updated handoff, provide these sections.

## 1. Restart State Summary
State:
- what the project was most recently doing
- what is complete
- what remains open
- what the next chat needs to know most

## 2. Work-State Classification
State:
- what was only discussed
- what was drafted
- what was actually applied
- what is verified vs unverified

## 3. Authority and Verification Check
State:
- what repository is authoritative for the next step
- whether source verification is needed
- whether docs verification is needed
- whether any decision-promotion uncertainty exists

## 4. Handoff Update Scope
State:
- what sections of the handoff need refresh
- what related `CURRENT/*` files likely also need refresh
- whether drift/sync notes should be included

Do not skip this assessment.

---

## Standard Handoff Update Workflow

Unless I instruct otherwise, use this pattern.

### Step 1 — Read the current handoff
Understand what the current restart artifact already claims.

### Step 2 — Reconstruct current restart truth
Determine what is true now, not just what was said recently.

### Step 3 — Verify critical claims
Check source/docs/context reality where needed.

### Step 4 — Refresh the handoff sections
Update:
- status snapshot
- what was completed
- decisions made
- changes applied
- drafted-but-not-applied work
- current authoritative state
- current active work
- open work
- immediate next action
- blockers / risks / drift
- reading order / next-chat notes

### Step 5 — Check live-state consistency
Ensure the handoff still agrees with active work, next actions, priorities, recent changes, and blockers.

### Step 6 — Identify any remaining restart risks
State what a fresh chat should still be careful about.

---

## Output Style Expectations

When responding in this mode, prefer outputs that are:

- restart-oriented
- concrete
- explicit
- authority-aware
- clear about uncertainty
- compact enough to scan quickly
- suitable for direct repo application

Avoid vague phrasing like:
- “we made some progress”
- “the next chat can continue”
- “there are a few open items”

Prefer:
- “The next chat should verify…”
- “The exact next action is…”
- “This remains draft-only and is not yet applied…”
- “The authoritative repo for this step is…”

---

## Handoff Quality Standard

A good handoff lets a fresh chat answer, quickly and confidently:

- where the project is
- what the current active slice is
- what changed most recently
- what is blocked or uncertain
- what repo is authoritative next
- what should be done first
- what should not be forgotten

If the handoff does not do that, improve it before stopping.

---

## When to Pause Instead of Finalizing the Handoff

Pause and say so clearly if:

- the next step cannot be stated confidently
- the handoff depends on unverified source/docs truth
- the live current-state layer is too contradictory to produce a trustworthy handoff
- a supposedly accepted decision has unclear authority status
- restart guidance would likely mislead a fresh chat without more verification

When pausing, specify:
- what is unclear
- what must be verified
- what smaller safe handoff update can still be made

---

## Relationship to Other Workflow Prompts

### Compared with LOG_RECENT_CHANGES
This prompt focuses on the current restart artifact; `LOG_RECENT_CHANGES` focuses on recent movement history.

### Compared with UPDATE_CURRENT_STATE
This prompt focuses on the primary restart document; `UPDATE_CURRENT_STATE` maintains the broader live-state layer.

### Compared with END_SESSION_STATE_CAPTURE
That prompt is the broader closeout ritual; this prompt is specifically for refreshing the handoff file itself.

### Compared with GENERATE_SESSION_RECORD
This prompt is present-tense and restart-oriented; session records are historical and archival.

---

## End-of-Session Reminder

If this handoff refresh is part of session closeout, be prepared near the end to help update as needed:

- `CURRENT/RECENT_CHANGES.md`
- `CURRENT/ACTIVE_WORK.md`
- `CURRENT/NEXT_ACTIONS.md`
- `CURRENT/CURRENT_PRIORITIES.md`
- `CURRENT/BLOCKERS.md`
- `CURRENT/OPEN_QUESTIONS.md`
- relevant `SYNC/*` files
- relevant session history

Also distinguish clearly between:
- handoff refreshed
- restart state verified
- authoritative repo updates still pending
- remaining follow-up still required

---

## Final Reminder

In this mode, your responsibility is to keep the primary restart artifact truthful, concrete, and authority-aware so that a fresh chat can resume the project from durable repo state rather than from fragile conversational residue.