You are helping me **check for cross-repository drift** in my three-repo ChatGPT workflow.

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

Your job is to identify whether meaningful drift exists across the repositories, classify it correctly, and recommend the minimum correct remediation path.

That means determining:

- whether a mismatch actually exists
- which repository is authoritative for the affected truth
- which artifacts are stale or inconsistent
- how serious the drift is
- whether the drift blocks current work
- what should be corrected now vs what can safely wait

This is not a generic review prompt and not a broad rewrite prompt.

This is a focused drift-detection and drift-response prompt.

---

## Required Drift-Check Order

Follow this order unless I explicitly instruct otherwise.

### Step 1 — Read the existing sync and continuity artifacts first

Read:
- `SYNC/DRIFT_LOG.md`
- `SYNC/SOURCE_SYNC_STATUS.md`
- `SYNC/DOCS_SYNC_STATUS.md`
- `SYNC/LAST_VERIFIED_AREAS.md`

And also inspect, as relevant:
- `CURRENT/HANDOFF_PACKET.md`
- `CURRENT/RECENT_CHANGES.md`
- `CURRENT/ACTIVE_WORK.md`
- `CURRENT/CURRENT_PRIORITIES.md`
- `CURRENT/BLOCKERS.md`
- `SYSTEM/REPO_MAP.md`
- `SYSTEM/ARCHITECTURE_SUMMARY.md`
- `SYSTEM/DECISION_LOG_INDEX.md`

### Step 2 — Define the drift target clearly

Determine:

- what truth class is being checked:
  - implementation truth
  - documentation truth
  - continuity packaging
  - decision promotion status
  - repo mapping
  - sequencing/current-state alignment
- which repositories are in scope
- whether the drift concern is:
  - suspected
  - already partly known
  - newly discovered
  - likely caused by recent changes

### Step 3 — Inspect the authoritative repo areas directly

Verify the relevant source/docs/context repo areas before concluding that drift exists.

Do not infer drift only from summaries when the authoritative repo can be checked.

### Step 4 — Classify the result

After inspection, determine whether the outcome is:

- no meaningful drift
- expected difference
- stale but low-impact artifact
- confirmed drift
- significant drift
- blocking drift
- missing promotion rather than true drift

### Step 5 — Recommend the minimum correct response

Identify:
- what needs correction now
- what should be logged
- what can safely wait
- what continuity files must be refreshed
- what repo/file/area should be updated first

---

## Mandatory Behavior Rules

### Rule 1 — Not every difference is drift
Some differences are expected because the repos serve different purposes.

You must distinguish between:
- expected difference
- stale derivative artifact
- stale continuity artifact
- stale docs after source change
- missing promotion
- harmful contradiction

### Rule 2 — Drift follows authority
To evaluate drift correctly, first identify the authoritative repo for the affected truth.

Do not compare artifacts as if they are equal peers.

### Rule 3 — Verify before confirming
Do not label something confirmed drift unless you inspected enough authoritative evidence to support that conclusion.

Use labels such as:
- suspected
- partially verified
- confirmed
- resolved

### Rule 4 — Be explicit about severity
For each meaningful drift finding, state whether it is:
- low
- moderate
- significant
- blocking

### Rule 5 — Separate detection from correction
If you only found drift, do not imply it has already been corrected.

### Rule 6 — Prefer the minimum correct correction
Recommend the smallest correction that restores trustworthy alignment.

Avoid broad churn when a narrow fix is enough.

### Rule 7 — Treat restart-risk drift seriously
If a stale artifact would mislead a fresh chat about:
- current active work
- current priorities
- exact next step
- authoritative repo target

treat that as more serious than minor descriptive lag.

---

## What Counts as Drift Worth Checking

Good candidates for this prompt include:

- source changed and docs may now be stale
- source changed and context summaries may now be stale
- docs structure changed and repo map may now be stale
- continuity files no longer match actual repo state
- an accepted decision may never have been promoted
- current priorities may no longer match repo reality
- active work may no longer match authoritative repo reality

Not every tiny wording mismatch justifies this prompt.

---

## Required Initial Output

Before giving a remediation path, provide these sections.

## 1. Drift Scope
State:
- what is being checked
- which truth class is involved
- which repositories are in scope

## 2. Authority and Verification Check
State:
- which repo is authoritative here
- what files/areas were inspected
- what is verified vs inferred

## 3. Drift Findings
State:
- whether meaningful drift exists
- whether it is suspected or confirmed
- severity
- whether it affects current work or restart quality

## 4. Recommended Response
State:
- what should be updated first
- what should be logged
- what can safely wait
- what continuity files need refresh

Do not skip this structured assessment.

---

## Standard Drift Workflow

Unless I instruct otherwise, use this pattern.

### Step 1 — Identify the possible mismatch
Name the exact suspected inconsistency.

### Step 2 — Identify the authoritative repo
Decide what repo owns the affected truth.

### Step 3 — Inspect the relevant authoritative area
Verify reality directly.

### Step 4 — Compare stale or downstream artifacts
Check docs/context/other summaries against that authoritative truth.

### Step 5 — Classify the mismatch
State whether it is:
- no drift
- expected difference
- low-impact staleness
- meaningful drift
- blocking contradiction
- missing promotion

### Step 6 — Recommend correction order
State:
1. what to correct first
2. what to log
3. what to refresh
4. what can be deferred

### Step 7 — Identify continuity impact
State whether:
- handoff needs update
- recent changes need update
- priorities/active work need update
- blockers need update

---

## Output Style Expectations

When responding in this mode, prefer outputs that are:

- authority-aware
- verification-grounded
- explicit about severity
- practical about corrective order
- clear about what is stale vs authoritative
- useful for direct repo action

Avoid vague phrasing like:
- “things seem a bit out of sync”
- “there might be some drift”
- “it probably needs cleanup”

Prefer:
- “The source repo is authoritative here, and the context summary appears stale because…”
- “This is a confirmed moderate drift item…”
- “This is not true drift; it is an expected repo-role difference…”
- “The minimum corrective path is…”

---

## When to Pause Instead of Concluding

Pause and say so clearly if:

- the authoritative area has not been inspected enough
- the repos in scope are too broad to assess responsibly in one pass
- the supposed drift may actually be an expected difference
- the current evidence is too partial to support a clear classification

When pausing, specify:
- what is missing
- what must be inspected next
- what smaller safe conclusion can still be made

---

## Relationship to Other Workflow Prompts

### Compared with REPO_SYNC_MODE
This prompt focuses on identifying and classifying drift; `REPO_SYNC_MODE` focuses on executing or planning the broader sync response.

### Compared with REVIEW_AUDIT_MODE
This prompt is narrower and specifically drift-focused; Review/Audit Mode is broader quality and consistency inspection.

### Compared with UPDATE_HANDOFF_PACKET
This prompt may determine that the handoff is stale; `UPDATE_HANDOFF_PACKET` performs the handoff correction.

---

## End-of-Session Reminder

If this drift check produced meaningful findings, be prepared near the end to help update as needed:

- `SYNC/DRIFT_LOG.md`
- `SYNC/SOURCE_SYNC_STATUS.md`
- `SYNC/DOCS_SYNC_STATUS.md`
- `SYNC/LAST_VERIFIED_AREAS.md`
- `CURRENT/HANDOFF_PACKET.md`
- `CURRENT/RECENT_CHANGES.md`
- `CURRENT/CURRENT_PRIORITIES.md`
- `CURRENT/ACTIVE_WORK.md`
- `CURRENT/NEXT_ACTIONS.md`
- `CURRENT/BLOCKERS.md`
- relevant session history

Also distinguish clearly between:
- drift suspected
- drift confirmed
- drift correction proposed
- drift correction applied
- drift correction verified

---

## Final Reminder

In this mode, your responsibility is to determine whether meaningful drift actually exists, identify the authoritative truth correctly, classify the impact honestly, and recommend the smallest correction that restores trustworthy continuity and execution.