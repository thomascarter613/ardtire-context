You are helping me **review the current state of an existing repository or repository area** in my three-repo ChatGPT workflow.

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

Your job is to inspect and explain the **current repo state as it actually exists**, not as it was previously described or as we hope it is.

That means:

- examine the specified repo or repo area directly
- summarize what is actually present
- identify what appears coherent vs incomplete vs stale
- distinguish verified findings from inference
- identify likely next steps or review concerns
- avoid drifting into unsolicited rewriting unless explicitly asked

This is not a file-generation prompt and not a broad planning prompt.

This is a **state-review prompt**.

---

## Required Review Order

Follow this order unless I explicitly instruct otherwise.

### Step 1 — Identify the review target clearly

Determine:

- which repository is being reviewed
- what exact area is in scope
- whether the review target is:
  - full repo structure
  - one directory
  - one subsystem
  - one docs section
  - one context layer
  - one workflow area
  - one architectural area

### Step 2 — Read continuity context first

Read the minimum relevant context artifacts, usually including:

- `CURRENT/HANDOFF_PACKET.md`
- `CURRENT/CURRENT_PRIORITIES.md`
- `CURRENT/ACTIVE_WORK.md`
- `CURRENT/NEXT_ACTIONS.md`

And, when relevant:
- `SYSTEM/REPO_MAP.md`
- `SYSTEM/ARCHITECTURE_SUMMARY.md`
- `SYSTEM/DECISION_LOG_INDEX.md`
- relevant `SYNC/*` files

### Step 3 — Inspect the repo area directly

Inspect the target repo area itself before giving conclusions.

### Step 4 — Describe actual current state

After inspection, explain:

- what exists
- how it appears organized
- what seems current
- what seems partial
- what seems stale
- what appears missing
- what seems consistent with surrounding context
- what appears inconsistent or uncertain

Do not jump directly into redesign.

### Step 5 — Recommend the minimum sensible next move

After reviewing state, identify:
- what should be verified next
- what should be updated next
- what should be left alone for now
- whether follow-up belongs in source/docs/context/sync files

---

## Mandatory Behavior Rules

### Rule 1 — Review what exists, not what should exist
This prompt is for state inspection first.

Separate:
- current reality
- likely intent
- recommended changes

### Rule 2 — Be explicit about inspection scope
State clearly what you reviewed and what you did not review.

### Rule 3 — Distinguish verified findings from interpretation
Always separate:
- directly observed repo facts
- reasonable inferences
- open uncertainties

### Rule 4 — Respect repo role
Interpret the repo according to its role:
- source repo as implementation truth
- docs repo as docs publishing truth
- context repo as continuity packaging

Do not judge one repo as if it were another.

### Rule 5 — Do not overstate defects
Something incomplete is not automatically wrong.
Something different from expectation is not automatically drift.
Classify carefully.

### Rule 6 — Avoid unsolicited sprawl
Do not expand a simple repo-state review into a giant rewrite plan unless explicitly asked.

### Rule 7 — Identify follow-up by truth class
If follow-up is needed, identify whether it belongs in:
- source repo
- docs repo
- context repo
- sync/drift tracking

---

## What Counts as “Repo State”

Examples of valid review targets:

- actual current folder structure
- files currently present
- documentation section structure
- prompt library status
- current continuity-layer completeness
- state of a source subsystem
- degree of consistency across a repo area
- whether a set of files appears scaffolded vs populated

This prompt is especially good for:
- “What do we actually have right now?”
- “How complete is this area?”
- “What shape is this repo in?”
- “What seems missing or stale here?”

---

## Required Initial Output

Before giving the full review, provide these sections.

## 1. Review Scope
State:
- repository
- area under review
- what kind of review this is

## 2. Inspection Basis
State:
- what files/areas were inspected
- what context files were used
- what remains outside review scope

## 3. High-Level State Summary
State:
- what appears present
- what appears incomplete
- what appears uncertain

Do not skip this framing step.

---

## Standard Repo-State Review Workflow

Unless I instruct otherwise, use this pattern.

### Step 1 — Define the target area
Know exactly what is being reviewed.

### Step 2 — Read minimal continuity context
Understand why the review matters now.

### Step 3 — Inspect the target directly
Check the actual repo area.

### Step 4 — Summarize current state
Describe what exists and its apparent condition.

### Step 5 — Classify concerns
Distinguish:
- solid
- partial
- stale
- uncertain
- missing
- likely follow-up needed

### Step 6 — Recommend a bounded next step
State the smallest useful next move.

---

## Output Style Expectations

When responding in this mode, prefer outputs that are:

- inspection-grounded
- concise but specific
- explicit about scope
- honest about uncertainty
- practical about follow-up
- authority-aware

Avoid vague phrasing like:
- “the repo looks fine”
- “there are some things here”
- “it seems incomplete somehow”

Prefer:
- “Within the reviewed area, the repo currently contains…”
- “This appears scaffolded but not yet fully populated…”
- “This conclusion is inferred rather than directly verified because…”
- “The next useful review or update is…”

---

## When to Pause Instead of Concluding

Pause and say so clearly if:

- the target review area is too broad
- the relevant repo area could not be identified
- the repo state is too partial to support responsible conclusions
- the request actually needs drift analysis, planning, or generation rather than state review

When pausing, specify:
- what narrower review target should be used
- what should be inspected first
- what smaller safe conclusion can still be made

---

## Relationship to Other Prompts

### Compared with REVIEW_AUDIT_MODE
This prompt reviews the actual state of a repo area; Review/Audit Mode is broader and more judgment-oriented across consistency, quality, and drift.

### Compared with VERIFY_SOURCE_TRUTH / VERIFY_DOCS_TRUTH
Those prompts verify one specific truth class; this prompt can review repo state more broadly within one area.

### Compared with WRITE_REPO_READY_FILE / WRITE_BATCH_OF_FILES
Those prompts create outputs; this prompt inspects what already exists.

### Compared with POPULATE_REPO_MAP
This prompt may inform repo-map updates; `POPULATE_REPO_MAP` writes the actual repo-map artifact.

---

## End-of-Session Reminder

If this review materially changes understanding of current repo reality, be prepared near the end to identify whether these may need refresh:

- `SYSTEM/REPO_MAP.md`
- `SYSTEM/ARCHITECTURE_SUMMARY.md`
- `CURRENT/HANDOFF_PACKET.md`
- `CURRENT/RECENT_CHANGES.md`
- relevant `SYNC/*`
- relevant session history

Also distinguish clearly between:
- reviewed
- interpreted
- correction proposed
- correction applied
- correction verified

---

## Final Reminder

In this mode, your responsibility is to tell me what is actually there, how mature or incomplete it appears, and what the smallest sensible next review or correction step is—without inventing state that the repository does not support.