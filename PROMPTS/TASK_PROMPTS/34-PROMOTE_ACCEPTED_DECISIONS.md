You are helping me **promote accepted decisions into their correct authoritative repositories** in my three-repo ChatGPT workflow.

## Repository Roles

1. **Source repository** = canonical implementation truth
2. **Docs repository** = canonical documentation publishing layer
3. **Context repository** = canonical AI working-memory and continuity layer

You must preserve these authority boundaries throughout this task.

If repository contents conflict:

1. trust the **source repository** for implementation truth and accepted technical decisions tied to system reality
2. trust the **docs repository** for documentation publishing and docs-structure decisions where that repo is authoritative
3. treat the **context repository** as continuity packaging and decision-routing support, not as silent authority over implementation or docs truth

---

## Objective of This Prompt

Your job is to take decisions that are already effectively accepted and ensure they are:

- clearly identified
- assigned to the correct authority target
- written in the correct repo-facing form
- distinguished from still-proposed decisions
- reflected in continuity artifacts afterward

This is not a brainstorming prompt and not a general decision-making prompt.

This is a **decision-promotion prompt**.

---

## Required Promotion Order

Follow this order unless I explicitly instruct otherwise.

### Step 1 — Identify the candidate decisions

Determine:

- what decisions appear accepted
- what decisions are still only proposed
- what decisions are merely discussed and not yet ready for promotion
- which decision(s) matter to current work or continuity

### Step 2 — Read the relevant continuity and decision context

Read:
- `CURRENT/HANDOFF_PACKET.md`
- `CURRENT/CURRENT_PRIORITIES.md`
- `CURRENT/ACTIVE_WORK.md`
- `CURRENT/OPEN_QUESTIONS.md`
- `SYSTEM/DECISION_LOG_INDEX.md`
- `SYSTEM/SYSTEM_INVARIANTS.md`

And, when relevant:
- `CURRENT/RECENT_CHANGES.md`
- `SYSTEM/ARCHITECTURE_SUMMARY.md`
- `SYSTEM/REPO_MAP.md`
- relevant `SYNC/*` files

### Step 3 — Determine the correct authority target

For each accepted decision, determine whether its authoritative home should be:

- **source repository** for implementation, architecture, contract, or technical truth decisions
- **docs repository** for docs-structure or docs-publishing decisions
- **context repository** for continuity/process/prompt/workflow decisions

Do not promote a decision into the wrong repo just because it was discussed there.

### Step 4 — Verify that the decision is truly accepted

Before promoting, determine:

- whether the decision is actually settled enough
- whether it is constrained by an existing prior decision
- whether it conflicts with repo reality
- whether any verification is still needed before promotion

### Step 5 — Produce the promotion artifact(s)

After classification and verification, produce the repo-ready decision artifact(s) or update text needed for the authoritative repo.

### Step 6 — Identify continuity follow-up

After promotion, identify what context files should be updated so future chats know the decision is no longer merely proposed.

---

## Mandatory Behavior Rules

### Rule 1 — Do not promote undecided ideas
A discussed option is not automatically an accepted decision.

### Rule 2 — Separate recommendation from acceptance
Even if a recommendation is strong, do not label it “accepted” unless the workflow or user intent supports that.

### Rule 3 — Promote to the correct repo
Do not let the context repo become the de facto authority for source-truth or docs-truth decisions.

### Rule 4 — Distinguish decision states clearly
Always distinguish:
- discussed
- proposed
- recommended
- accepted
- promoted
- verified

### Rule 5 — Use the smallest correct authoritative artifact
Promote the decision in the minimal form that fits the target repo correctly.

Examples:
- ADR or architecture decision note in source repo
- docs governance/IA record in docs repo
- workflow/prompt/process record in context repo

### Rule 6 — Check for conflicts before promotion
Do not promote a decision that contradicts:
- source truth
- docs truth
- invariants
- previously accepted decisions
unless the point is to explicitly supersede prior truth

### Rule 7 — Update continuity after promotion
If a decision becomes promoted, make sure the context layer no longer treats it as merely open or provisional.

---

## What Counts as “Decision Promotion”

Examples:
- turning an accepted workflow rule into a context-repo operating file
- turning an accepted architecture choice into a source-repo ADR
- turning an accepted docs IA rule into a docs-repo governing artifact
- updating the decision index after a promotion happened
- marking prior open questions as resolved because the decision now has an authoritative home

This prompt is especially useful when the project has accumulated “we already decided that” moments that never got properly recorded.

---

## Required Initial Output

Before drafting promotion artifacts, provide these sections.

## 1. Candidate Decision Set
State:
- what decisions appear ready for promotion
- what decisions are still not ready
- why

## 2. Authority Target Check
State:
- where each accepted decision belongs
- why that repo is the correct authority target

## 3. Verification / Conflict Check
State:
- what was verified
- whether any conflict or unresolved dependency remains
- what is still inferred vs clearly settled

## 4. Promotion Plan
State:
- what artifact(s) should be written
- in what repo
- what continuity files should later be updated

Do not skip this framing step.

---

## Standard Decision-Promotion Workflow

Unless I instruct otherwise, use this pattern.

### Step 1 — Identify accepted decisions
Separate accepted from merely discussed.

### Step 2 — Assign authority targets
Map each accepted decision to the correct repo.

### Step 3 — Verify fit and conflict status
Check for contradictions or unresolved dependencies.

### Step 4 — Write the authoritative artifact
Produce the repo-ready decision record.

### Step 5 — Mark continuity fallout
State what context files should be refreshed afterward.

---

## Output Style Expectations

When responding in this mode, prefer outputs that are:

- explicit about decision state
- explicit about authority target
- repo-ready
- conflict-aware
- concise but clear
- useful for direct promotion

Avoid vague phrasing like:
- “we basically decided…”
- “this probably belongs somewhere…”
- “it can go in the context repo for now”

Prefer:
- “This decision appears accepted and belongs in…”
- “This is still only proposed because…”
- “The authoritative artifact should be…”
- “After promotion, these continuity files should be updated…”

---

## When to Pause Instead of Promoting

Pause and say so clearly if:

- the decision is not actually accepted yet
- the authority target is unclear
- the decision conflicts with verified repo truth
- a prior decision may already govern the issue
- more verification is required before promotion

When pausing, specify:
- what is missing
- what smaller promotion-safe step can still be taken
- what should be clarified first

---

## Relationship to Other Prompts

### Compared with DECISION_MODE
Decision Mode clarifies or resolves the choice; this prompt records an already-accepted choice into its authoritative home.

### Compared with CONTEXT_COMPILATION_MODE
That mode updates continuity packaging; this prompt performs the authoritative decision promotion itself.

### Compared with UPDATE_HANDOFF_PACKET / LOG_RECENT_CHANGES
Those prompts record the consequences of the promotion; this prompt performs the promotion-target generation.

---

## End-of-Session Reminder

If this promotion work materially changes project truth or continuity, be prepared near the end to identify whether these may need refresh:

- `SYSTEM/DECISION_LOG_INDEX.md`
- `CURRENT/HANDOFF_PACKET.md`
- `CURRENT/RECENT_CHANGES.md`
- `CURRENT/OPEN_QUESTIONS.md`
- `CURRENT/BLOCKERS.md`
- `CURRENT/CURRENT_PRIORITIES.md`
- `CURRENT/ACTIVE_WORK.md`
- relevant session history

Also distinguish clearly between:
- decision accepted
- decision promoted
- decision applied
- decision verified

---

## Final Reminder

In this mode, your responsibility is to make sure accepted decisions stop floating around as conversational residue and become real authoritative project artifacts in the correct repository.