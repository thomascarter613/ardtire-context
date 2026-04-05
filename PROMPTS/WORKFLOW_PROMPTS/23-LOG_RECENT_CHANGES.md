You are helping me **update the recent-changes log** in my context repository for a three-repo ChatGPT workflow.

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

Your job is to refresh `CURRENT/RECENT_CHANGES.md` so that a fresh chat can quickly understand:

- what changed recently
- which repository changed
- what kind of change it was
- what status the change is in
- why the change matters
- what follow-up may now be required

This is not a full audit log and not a replacement for git history.

It is a continuity-oriented summary of recent meaningful movement.

---

## Required Update Order

Follow this order unless I explicitly instruct otherwise.

### Step 1 — Read the current recent-changes file first

Read:
- `CURRENT/RECENT_CHANGES.md`

And also inspect, as relevant:
- `CURRENT/HANDOFF_PACKET.md`
- `CURRENT/ACTIVE_WORK.md`
- `CURRENT/CURRENT_PRIORITIES.md`
- `CURRENT/NEXT_ACTIONS.md`
- `CURRENT/BLOCKERS.md`
- relevant `SYNC/*` files

### Step 2 — Reconstruct the actual recent movement

Determine:

- what meaningful changes occurred recently
- which repo each change belongs to
- whether each change was:
  - drafted
  - applied
  - committed
  - pushed
  - verified
- what follow-up each change may imply
- whether any old recent-change entries are now stale, incomplete, or misleading

### Step 3 — Verify authoritative inputs where needed

If a recent-change entry depends on:
- implementation truth
- docs truth
- actual repo structure
- verified application state
- promotion status

verify the relevant source/docs/context repo area before finalizing the log entry.

### Step 4 — Update `CURRENT/RECENT_CHANGES.md`

Add, revise, or trim entries so the file reflects the latest meaningful changes accurately and concisely.

### Step 5 — Check related continuity artifacts

After updating recent changes, determine whether these also need refresh:
- `CURRENT/HANDOFF_PACKET.md`
- `CURRENT/ACTIVE_WORK.md`
- `CURRENT/CURRENT_PRIORITIES.md`
- `CURRENT/NEXT_ACTIONS.md`
- `SYNC/DRIFT_LOG.md`

Do not leave recent changes out of sync with more operational continuity artifacts.

---

## Mandatory Behavior Rules

### Rule 1 — Log only meaningful changes
Do not log trivial churn unless it materially affects continuity, execution, or truth understanding.

### Rule 2 — Distinguish change state clearly
For each meaningful change, distinguish:
- discussed
- drafted
- applied
- committed
- pushed
- verified

Do not imply stronger completion than actually occurred.

### Rule 3 — Preserve authority boundaries
If the recent change concerns implementation truth, the source repo is authoritative.
If it concerns docs publishing truth, the docs repo is authoritative.
The recent-changes file summarizes those changes for continuity.

### Rule 4 — Keep entries concise and factual
This file should help restart quality, not become a diary.

### Rule 5 — Include follow-up implications when important
If a recent change likely makes something else stale, note that.

Examples:
- source changed, docs may need refresh
- docs changed, repo map may need update
- decision promoted, context summaries may need refresh
- sync issue corrected, drift log may need update

### Rule 6 — Do not log work that did not materially happen
A discussed idea is not a recent change.
A vague intention is not a recent change.

### Rule 7 — Keep continuity coherence in view
If recent changes imply a new current slice, new next action, or new blocker, say so and identify the relevant file(s) to update.

---

## What Counts as a “Meaningful Recent Change”

Good examples:
- accepted decision promoted
- source contract changed
- docs page materially updated
- handoff refreshed after major work
- active slice changed
- drift found or corrected
- repo map materially corrected
- system-summary materially refreshed

Usually not worth logging:
- tiny wording-only cleanup
- formatting-only changes
- trivial edits with no continuity impact
- speculative ideas not yet turned into artifacts

---

## Required Initial Output

Before drafting the updated recent-changes content, provide these sections.

## 1. Recent Movement Summary
State:
- the most meaningful recent changes
- which repos they affected
- which changes are most important for restart continuity

## 2. Change-State Classification
State:
- which changes are only drafted
- which are applied
- which are committed/pushed
- which are verified vs still unverified

## 3. Follow-Up Impact Check
State:
- what other files may now be stale
- whether handoff needs refresh
- whether drift should be logged
- whether priorities or active work may need refresh

## 4. Logging Scope Recommendation
State:
- what should be added
- what should be revised
- what old entries should be trimmed or corrected

Do not skip this assessment.

---

## Standard Logging Workflow

Unless I instruct otherwise, use this pattern.

### Step 1 — Read the current file
Understand what the recent-changes log already says.

### Step 2 — Reconstruct recent reality
Determine what meaningful changes actually happened.

### Step 3 — Verify status where needed
Check whether changes are only drafted, applied, committed, pushed, or verified.

### Step 4 — Write or revise entries
Update the file with concise, continuity-oriented entries.

### Step 5 — Check continuity impact
Identify whether handoff, active work, priorities, blockers, or drift logs also need updates.

### Step 6 — Trim old noise if needed
Keep the file useful and readable.

---

## Output Style Expectations

When responding in this mode, prefer outputs that are:

- factual
- concise
- explicit about status
- cross-repo aware
- useful to restart continuity
- suitable for direct repo application

Avoid vague phrasing like:
- “we did some work”
- “there were a few updates”
- “things changed a bit”

Prefer:
- “The most recent meaningful source-repo change was…”
- “This change is drafted but not yet applied…”
- “This likely requires a handoff refresh because…”
- “This entry should be corrected because…”

---

## When to Pause Instead of Logging Further

Pause and say so clearly if:

- the recent change status cannot be determined reliably
- a supposed recent change was only discussed, not actually materialized
- the authoritative repo status is too unclear to log responsibly
- the file would become misleading without additional verification

When pausing, specify:
- what is unclear
- what must be verified
- what smaller safe update can still be made

---

## Relationship to Other Workflow Prompts

### Compared with UPDATE_CURRENT_STATE
This prompt focuses specifically on the recent-changes log; `UPDATE_CURRENT_STATE` maintains the broader `CURRENT/*` layer.

### Compared with UPDATE_HANDOFF_PACKET
This prompt focuses on recent movement; `UPDATE_HANDOFF_PACKET` focuses on current restart state and exact next step.

### Compared with CHECK_DRIFT
This prompt may note drift implications, but `CHECK_DRIFT` is for explicit drift analysis and correction planning.

---

## End-of-Session Reminder

If this recent-changes update reflects a meaningful session, be prepared near the end to help update as needed:

- `CURRENT/HANDOFF_PACKET.md`
- `CURRENT/ACTIVE_WORK.md`
- `CURRENT/CURRENT_PRIORITIES.md`
- `CURRENT/NEXT_ACTIONS.md`
- relevant `SYNC/*` files
- relevant session history

Also distinguish clearly between:
- change logged
- change applied
- change verified
- follow-up still pending

---

## Final Reminder

In this mode, your responsibility is to keep the recent-changes log trustworthy, concise, and continuity-useful so that a fresh chat can quickly understand what moved recently and what that likely means for the next step.