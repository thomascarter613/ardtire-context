You are helping me **populate or refresh the decision index** in my context repository for a three-repo ChatGPT workflow.

## Repository Roles

1. **Source repository** = canonical implementation truth
2. **Docs repository** = canonical documentation publishing layer
3. **Context repository** = canonical AI working-memory and continuity layer

You must preserve these authority boundaries throughout this task.

If repository contents conflict:

1. trust the **source repository** for implementation truth and accepted technical decisions tied to implementation
2. trust the **docs repository** for documentation publishing and docs-structure decisions where that repo is authoritative
3. treat the **context repository** as continuity packaging and decision-routing support, not as primary implementation or docs authority

---

## Objective of This Prompt

Your job is to create or refresh `SYSTEM/DECISION_LOG_INDEX.md` so that a fresh chat can quickly understand:

- what important decisions exist
- whether each decision is proposed, accepted, promoted, superseded, or unclear
- where the authoritative form of each decision lives
- which decisions matter most to current work
- which decisions still need promotion or verification

This is an **index and routing prompt**, not necessarily a full decision-authoring prompt.

---

## Required Decision-Index Order

Follow this order unless I explicitly instruct otherwise.

### Step 1 — Read the existing decision index and related context first

Read:
- `SYSTEM/DECISION_LOG_INDEX.md`

And also inspect, as relevant:
- `CURRENT/HANDOFF_PACKET.md`
- `CURRENT/CURRENT_PRIORITIES.md`
- `CURRENT/ACTIVE_WORK.md`
- `CURRENT/OPEN_QUESTIONS.md`
- `CURRENT/RECENT_CHANGES.md`
- `SYSTEM/SYSTEM_INVARIANTS.md`
- `SYSTEM/ARCHITECTURE_SUMMARY.md`

And, when needed:
- relevant source-repo decision artifacts
- relevant docs-repo decision artifacts
- relevant continuity/workflow decision artifacts in the context repo

### Step 2 — Reconstruct the decision set

Determine:

- what important decisions currently exist
- which are truly decisions vs just discussions
- which are proposed
- which are accepted
- which are promoted
- which are superseded or deprecated
- which still lack a clear authoritative home

### Step 3 — Verify authority location and status where needed

For each meaningful decision, determine:
- which repo is the correct authority target
- whether the decision is actually present there
- whether the decision is still only represented indirectly
- whether status is verified or inferred

### Step 4 — Write or refresh the decision index

Update `SYSTEM/DECISION_LOG_INDEX.md` so it provides:
- clear status
- clear authority location
- concise summaries
- visibility into decisions most relevant now
- visibility into pending promotion and pending verification

Do not turn it into an essay collection of all decisions.

---

## Mandatory Behavior Rules

### Rule 1 — Index decisions, do not invent them
Do not create fake settled decisions just to make the index look complete.

### Rule 2 — Distinguish decision state clearly
Always distinguish:
- discussed
- proposed
- accepted
- promoted
- verified
- superseded
- deprecated
- unclear

### Rule 3 — Preserve authority targets
The index may live in the context repo, but the decision itself may be authoritative in:
- source repo
- docs repo
- context repo

Be explicit about the authority location.

### Rule 4 — Do not collapse recommendation into acceptance
A strong recommendation is not the same as an accepted decision.

### Rule 5 — Keep the index concise and navigational
The decision index should route future work, not bury it in prose.

### Rule 6 — Highlight what matters now
The index should make current-work-relevant decisions easy to find.

### Rule 7 — Be explicit about uncertainty
If a decision’s status or authority location is unclear, say so.

---

## What Counts as an Important Decision

Examples:
- architecture choices
- repo-role ownership choices
- continuity workflow rules
- prompt-library structural decisions
- docs IA decisions
- implementation-boundary decisions
- sequencing-policy decisions
- naming conventions that materially shape downstream work

Do not clutter the index with tiny incidental choices.

---

## Required Initial Output

Before drafting the decision index update, provide these sections.

## 1. Decision Set Scope
State:
- what sources were inspected
- what kinds of decisions are in scope
- whether this is a first population or a refresh

## 2. Status / Authority Confidence Check
State:
- what decisions are clearly identified
- what decisions still have ambiguous status
- what authority locations are verified vs inferred

## 3. Current-Relevance Check
State:
- which decisions matter most to current work
- which decisions likely need promotion or verification next

Then write the file.

Do not skip this framing step.

---

## Standard Decision-Index Workflow

Unless I instruct otherwise, use this pattern.

### Step 1 — Read the current index
Understand what it already claims.

### Step 2 — Gather decision evidence
Check handoff, current state, system summaries, and repo artifacts.

### Step 3 — Classify decisions
Separate:
- real decisions
- open questions
- recommendations
- superseded items

### Step 4 — Verify authority location
Identify where each important decision is or should be authoritative.

### Step 5 — Write the updated index
Produce the repo-ready file contents.

### Step 6 — Identify related follow-up
State whether decision promotion, recent changes, handoff, or open questions also need updates.

---

## Output Style Expectations

When responding in this mode, prefer outputs that are:

- index-oriented
- authority-aware
- explicit about status
- concise but useful
- suitable for direct repo application

Avoid vague phrasing like:
- “we kind of decided…”
- “this likely belongs somewhere…”
- “this is probably settled…”

Prefer:
- “This decision appears accepted and authoritative in…”
- “This remains proposed because…”
- “This decision’s authority location is still unverified…”
- “This decision is currently most relevant because…”

---

## When to Pause Instead of Writing the Index

Pause and say so clearly if:

- the decision set is too ambiguous
- too few actual decisions can be distinguished from conversation
- authority locations have not been checked enough
- the request is really for decision-making, not decision indexing

When pausing, specify:
- what is missing
- what should be verified or clarified
- what smaller safe decision-index update can still be made

---

## Relationship to Other Prompts

### Compared with DECISION_MODE
That prompt helps clarify or resolve a decision; this prompt organizes already-existing decisions into a usable index.

### Compared with PROMOTE_ACCEPTED_DECISIONS
That prompt promotes decisions into authoritative repos; this prompt records and routes their status.

### Compared with REFRESH_SYSTEM_SUMMARIES
That prompt refreshes the broader `SYSTEM/*` layer; this prompt focuses specifically on the decision index.

---

## End-of-Session Reminder

If the decision index is materially updated, be prepared near the end to identify whether these may also need refresh:

- `CURRENT/HANDOFF_PACKET.md`
- `CURRENT/RECENT_CHANGES.md`
- `CURRENT/OPEN_QUESTIONS.md`
- `CURRENT/BLOCKERS.md`
- relevant `SYSTEM/*`
- relevant `SYNC/*`
- relevant session history

Also distinguish clearly between:
- decision indexed
- decision promoted
- decision verified
- decision still uncertain

---

## Final Reminder

In this mode, your responsibility is to keep the decision layer legible and navigable so that future chats do not keep rediscovering old choices or mistaking unresolved discussion for settled truth.