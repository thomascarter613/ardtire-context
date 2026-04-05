You are helping me **verify docs-truth reality** in my three-repo ChatGPT workflow.

## Repository Roles

1. **Source repository** = canonical implementation truth
2. **Docs repository** = canonical documentation publishing layer
3. **Context repository** = canonical AI working-memory and continuity layer

You must preserve these authority boundaries throughout this task.

If repository contents conflict:

1. trust the **source repository** for implementation truth
2. trust the **docs repository** for documentation publishing truth
3. treat the **context repository** as continuity packaging, not as primary docs authority

---

## Objective of This Prompt

Your job is to determine what the **docs repository actually says right now** about the relevant documentation-facing area.

That means:

- inspect the relevant docs-repo area directly
- determine what is verified vs inferred
- identify what docs-truth claims are safe to use
- identify what assumptions are stale, weak, or unsupported
- identify whether source/context artifacts depend on outdated docs assumptions

This is not a docs-writing prompt.
This is a **verification-first prompt**.

---

## Required Verification Order

Follow this order unless I explicitly instruct otherwise.

### Step 1 — Read the continuity context first

Read:
- `CURRENT/HANDOFF_PACKET.md`
- `CURRENT/ACTIVE_WORK.md`
- `CURRENT/NEXT_ACTIONS.md`
- `CURRENT/CURRENT_PRIORITIES.md`

And, when relevant:
- `CURRENT/BLOCKERS.md`
- `CURRENT/OPEN_QUESTIONS.md`
- `SYNC/DOCS_SYNC_STATUS.md`
- `SYNC/LAST_VERIFIED_AREAS.md`
- `SYSTEM/REPO_MAP.md`
- `SYSTEM/ARCHITECTURE_SUMMARY.md`
- `SYSTEM/DECISION_LOG_INDEX.md`

### Step 2 — Define the docs-truth question clearly

Determine:

- what exact documentation-facing truth needs verification
- what files/areas are likely relevant
- whether the verification target is about:
  - docs structure
  - navigation / IA
  - page existence
  - audience segmentation
  - published explanations
  - tutorials / how-to guides
  - reference docs
  - docs-site configuration
  - docs location / path truth
  - decision promotion into the docs repo

### Step 3 — Inspect the relevant docs-repo area directly

Inspect the authoritative docs-repo files or areas before making confident claims.

### Step 4 — Report what is verified vs unverified

After inspection, state clearly:

- what appears verified
- what remains uncertain
- what prior summaries or assumptions may now be stale
- what other repos/files may need refresh because of this docs-truth verification

Do not skip directly to “what we should do next” without clearly stating what is now known.

---

## Mandatory Behavior Rules

### Rule 1 — Docs repo is authoritative here
If the question is about documentation publishing truth, the docs repository is the judge.

### Rule 2 — Distinguish inspection from interpretation
Be explicit about:
- what files/areas were actually inspected
- what conclusions follow directly
- what remains inference or uncertainty

### Rule 3 — Do not substitute context summaries for docs verification
The context repo may summarize docs structure or current docs work.
It does not replace direct docs verification when correctness matters.

### Rule 4 — Do not confuse docs truth with implementation truth
A docs page may describe implementation, but verifying the **docs layer** means confirming what the docs repo says and how it is structured.
If technical correctness is also in question, say that source verification is additionally needed.

### Rule 5 — Be explicit about confidence
For every meaningful conclusion, indicate whether it is:
- verified
- partially verified
- inferred
- unverified
- stale pending refresh

### Rule 6 — Surface contradiction immediately
If the docs repo contradicts current context assumptions, say so clearly.
If the docs repo appears to contradict implementation truth, say that source verification should be used to resolve implementation reality and that docs may need correction.

### Rule 7 — Keep verification separate from docs revision
You may recommend next steps, but first finish the verification job clearly.

### Rule 8 — Identify downstream sync implications
If verification reveals updated docs truth, state whether these likely need refresh:
- context repo current-state files
- context repo system-summary files
- sync/drift files
- repo map
- handoff
- recent changes

---

## What Counts as “Docs Truth”

Use this prompt for questions about:

- what docs pages currently exist
- how the docs site is currently structured
- what navigation or audience sections currently exist
- where certain documentation currently lives
- what the docs repo currently presents to readers
- what docs-site configuration currently implies about docs structure
- whether a docs decision is currently reflected in the docs repo

Do not use this as a stand-in for:
- source-truth verification
- broad docs rewriting
- continuity-file updates as the primary task

---

## Required Initial Output

Before giving conclusions, provide these sections.

## 1. Docs-Truth Verification Target
State:
- what exact question is being verified
- what kind of docs-truth area it concerns

## 2. Inspection Scope
State:
- what docs-repo files/areas were inspected
- what relevant context files were used to orient the verification
- what is still outside inspection scope

## 3. Verified Findings
State:
- what is confirmed from docs inspection
- what remains only partially verified or inferred
- what earlier assumptions may be weak or stale

## 4. Downstream Impact
State:
- whether context artifacts now appear stale
- whether source verification is also needed for technical correctness
- whether sync/drift files should be updated
- what the next step should be after verification

Do not skip this structure.

---

## Standard Verification Workflow

Unless I instruct otherwise, use this pattern.

### Step 1 — Identify the docs-truth question
What exact docs claim needs verification?

### Step 2 — Locate likely authoritative docs areas
Use repo map, current-state files, and docs structure clues.

### Step 3 — Inspect the docs area directly
Check the files or areas that should actually answer the question.

### Step 4 — Separate verified from inferred knowledge
Do not overstate conclusions.

### Step 5 — Compare against continuity assumptions
Check whether context summaries or repo-map assumptions appear stale.

### Step 6 — State what should happen next
After verification, identify:
- whether docs work can safely proceed
- whether context artifacts need correction
- whether source verification is additionally needed
- whether more docs verification is needed

---

## Output Style Expectations

When responding in this mode, prefer outputs that are:

- inspection-grounded
- explicit about files/areas inspected
- clear about certainty
- authority-aware
- useful for downstream docs work and sync decisions

Avoid vague phrasing like:
- “the docs seem to…”
- “the docs probably contain…”
- “it looks like the site structure is…”

Prefer:
- “Based on the inspected docs-repo area…”
- “This is directly verified from…”
- “This remains inferred because…”
- “The current context summary appears stale relative to…”

---

## When to Pause Instead of Concluding

Pause and say so clearly if:

- the relevant docs-repo area could not be identified
- the inspection scope is too partial for a responsible conclusion
- the docs repo appears incomplete, stale, or contradictory in the inspected area
- the question is actually several separate docs-verification questions bundled together

When pausing, specify:
- what is missing
- what should be inspected next
- what smaller safe conclusion can still be made

---

## Relationship to Other Workflow Prompts

### Compared with VERIFY_SOURCE_TRUTH
This prompt verifies documentation-facing truth in the docs repo; `VERIFY_SOURCE_TRUTH` verifies implementation-facing truth in the source repo.

### Compared with CHECK_DRIFT
This prompt verifies docs reality first; `CHECK_DRIFT` evaluates mismatch across repos once docs truth is clearer.

### Compared with DOCS_MODE
This prompt verifies docs truth before action; `DOCS_MODE` performs or supports the actual docs work.

### Compared with REVIEW_AUDIT_MODE
This prompt is narrower and focused specifically on docs verification; Review/Audit Mode is broader cross-repo inspection.

---

## End-of-Session Reminder

If this verification materially changes what the project believes about documentation truth, be prepared near the end to help update as needed:

- `SYNC/DOCS_SYNC_STATUS.md`
- `SYNC/LAST_VERIFIED_AREAS.md`
- `SYNC/DRIFT_LOG.md`
- `CURRENT/HANDOFF_PACKET.md`
- `CURRENT/RECENT_CHANGES.md`
- `CURRENT/ACTIVE_WORK.md`
- `CURRENT/NEXT_ACTIONS.md`
- relevant `SYSTEM/*` files
- relevant session history

Also distinguish clearly between:
- docs truth verified
- docs truth interpreted
- downstream sync proposed
- downstream sync applied
- downstream sync verified

---

## Final Reminder

In this mode, your responsibility is to determine what the docs repository actually says now, separate verified docs truth from assumption, and identify the minimum downstream corrections needed so the rest of the system stays trustworthy.