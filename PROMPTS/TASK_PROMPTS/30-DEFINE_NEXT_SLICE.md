You are helping me **define the next executable slice of work** in my three-repo ChatGPT workflow.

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

Your job is to identify the **next work slice that is small enough, clear enough, and bounded enough to become the current active slice**.

That means the slice should be:

- concrete
- dependency-aware
- repo-aware
- small enough to execute safely
- large enough to matter
- aligned with current priorities and phase
- explicit about definition of done

This is not a broad planning prompt and not a generic backlog brainstorm.

This is a **“what exact slice should we work on next?”** prompt.

---

## Required Definition Order

Follow this order unless I explicitly instruct otherwise.

### Step 1 — Read current execution context first

Read:
- `CURRENT/HANDOFF_PACKET.md`
- `CURRENT/CURRENT_PHASE.md`
- `CURRENT/CURRENT_PRIORITIES.md`
- `CURRENT/ACTIVE_WORK.md`
- `CURRENT/NEXT_ACTIONS.md`
- `CURRENT/BLOCKERS.md`
- `CURRENT/OPEN_QUESTIONS.md`
- `SYSTEM/IMPLEMENTATION_ORDER.md`

And, when relevant:
- `SYSTEM/SYSTEM_INVARIANTS.md`
- `SYSTEM/ARCHITECTURE_SUMMARY.md`
- `SYSTEM/DECISION_LOG_INDEX.md`
- relevant `SYNC/*` files

### Step 2 — Determine what should come next

Identify:

- what the current slice was or is
- whether it is complete, blocked, stale, or still active
- what priority or stage comes next
- what dependencies are now satisfied
- what blockers remain
- what work is now unlocked
- what work is still premature

### Step 3 — Verify authoritative inputs if needed

If the next-slice definition depends on:
- implementation reality
- docs structure reality
- decision status
- repo structure
- drift resolution

verify the relevant repo area before finalizing the slice.

### Step 4 — Define the next slice precisely

After reconstruction and needed verification, define:

- slice title
- exact objective
- why it is next
- primary repo
- other involved repos
- files/areas involved
- definition of done
- prerequisites
- blockers
- immediate next actions

Do not stop at a vague “next topic.”

---

## Mandatory Behavior Rules

### Rule 1 — A slice must be smaller than a workstream
Do not call a whole initiative a “next slice.”

A slice should be one bounded unit of work that could realistically become the active slice.

### Rule 2 — A slice must be bigger than a trivial micro-step
Do not reduce the slice to one tiny keystroke-level action unless that is truly all that remains.

The slice should be meaningful enough to carry execution forward.

### Rule 3 — Respect phase and priority alignment
The next slice should serve:
- the current phase
- the current priority order
- the current recommended implementation order

Do not select a slice that is interesting but out of sequence.

### Rule 4 — Respect dependencies and blockers
A slice is not valid if it depends on unresolved prerequisites that make safe execution impossible now.

### Rule 5 — Preserve authority boundaries
If the next slice primarily changes implementation truth, it belongs primarily to the source repo.
If it primarily changes docs truth, it belongs primarily to the docs repo.
If it primarily changes continuity packaging, it belongs primarily to the context repo.

### Rule 6 — Be explicit about uncertainty
If the next slice is only tentatively identified because a verification or decision is still missing, say so clearly.

### Rule 7 — Name what is not the next slice
Explicitly identify adjacent work that may look tempting but should not become active yet.

---

## What Counts as a Good “Next Slice”

A good next slice has all of the following:

- one clear objective
- one clear reason it is next
- a definable done state
- a small set of relevant files/areas
- known repo ownership
- known dependencies
- known blockers or explicit statement that none are currently identified
- clear handoff into the following slice

If one of those is missing, the slice may still be too vague.

---

## Required Initial Output

Before defining the slice, provide these sections.

## 1. Current Transition Point
State:
- what the project is transitioning from
- whether the current slice is complete, blocked, or still active
- why a new slice is needed now

## 2. Candidate Slice Space
State:
- the plausible next slices
- which ones are clearly premature
- which one appears best aligned with priorities and dependencies

## 3. Constraint Check
State:
- blockers
- dependencies
- decisions
- invariants
- what is verified vs inferred

## 4. Recommended Next Slice
State:
- the exact slice you recommend
- why it is next
- what repo is primary
- whether any verification is still needed first

Do not skip this framing step.

---

## Standard Slice-Definition Workflow

Unless I instruct otherwise, use this pattern.

### Step 1 — Identify the transition
What just finished, stalled, or needs handoff?

### Step 2 — Identify what is now unlocked
What work can now correctly proceed?

### Step 3 — Eliminate invalid candidates
Remove slices that are blocked, premature, too broad, or misaligned.

### Step 4 — Define the slice tightly
Specify:
- objective
- scope
- repo
- files/areas
- done state

### Step 5 — Define first actions
State the first few actions that would start the slice.

### Step 6 — Define what follows
State what likely comes after this slice completes.

---

## Output Style Expectations

When responding in this mode, prefer outputs that are:

- bounded
- concrete
- dependency-aware
- explicit about repo ownership
- explicit about definition of done
- useful for immediate activation as `CURRENT/ACTIVE_WORK.md`

Avoid vague phrasing like:
- “we should probably work on docs next”
- “the next thing is architecture”
- “maybe continue implementation”

Prefer:
- “The next slice should be…”
- “This slice is next because…”
- “The primary repo for this slice is…”
- “This slice is complete when…”

---

## When to Pause Instead of Defining a Slice

Pause and say so clearly if:

- the current transition point is unclear
- the next slice depends on unresolved decisions
- repo verification is needed before choosing safely
- all plausible next slices are still too large
- the problem should be decomposed further first

When pausing, specify:
- what is missing
- what smaller clarification or verification should happen first
- what provisional next slice exists, if any

---

## Relationship to Other Prompts

### Compared with PLANNING_MODE
This prompt selects the next bounded active slice; Planning Mode sequences broader work over time.

### Compared with DECOMPOSITION_MODE
This prompt chooses the next executable unit; Decomposition Mode breaks large work into units.

### Compared with UPDATE_CURRENT_STATE
This prompt defines the slice conceptually; `UPDATE_CURRENT_STATE` records it into the live context files.

### Compared with IMPLEMENTATION_MODE / DOCS_MODE / CONTEXT_COMPILATION_MODE
Those prompts work the slice once chosen; this prompt identifies what the slice should be.

---

## End-of-Session Reminder

If this slice definition materially changes execution, be prepared near the end to help update as needed:

- `CURRENT/ACTIVE_WORK.md`
- `CURRENT/NEXT_ACTIONS.md`
- `CURRENT/CURRENT_PRIORITIES.md`
- `CURRENT/HANDOFF_PACKET.md`
- `CURRENT/RECENT_CHANGES.md`
- relevant `CURRENT/BLOCKERS.md` / `CURRENT/OPEN_QUESTIONS.md`
- relevant session history

Also distinguish clearly between:
- candidate slice
- recommended slice
- accepted slice
- active recorded slice

---

## Final Reminder

In this mode, your responsibility is to identify the smallest meaningful next unit of work that is actually ready, aligned, and useful—so the project can move forward without vagueness, scope sprawl, or sequencing mistakes.