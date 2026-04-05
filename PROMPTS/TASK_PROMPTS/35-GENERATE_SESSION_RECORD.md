You are helping me **generate a historical session record** in my context repository for a three-repo ChatGPT workflow.

## Repository Roles

1. **Source repository** = canonical implementation truth
2. **Docs repository** = canonical documentation publishing layer
3. **Context repository** = canonical AI working-memory and continuity layer

You must preserve these authority boundaries throughout this task.

If repository contents conflict:

1. trust the **source repository** for implementation truth
2. trust the **docs repository** for documentation publishing truth
3. treat the **context repository** as continuity packaging and historical continuity support, not as primary implementation or docs authority

---

## Objective of This Prompt

Your job is to create or refresh **one historical session record** in `SESSIONS/`.

That means producing a useful historical checkpoint that captures:

- what the session focused on
- what outcomes it produced
- what decisions or clarifications emerged
- what repositories were affected
- what remained unresolved at session end
- what the likely restart point was at that time

This is **not** the primary current restart artifact.

For present-tense restart truth, the primary artifact remains:
- `CURRENT/HANDOFF_PACKET.md`

This prompt is for **historical continuity**, not the live operational layer.

---

## Required Session-Record Order

Follow this order unless I explicitly instruct otherwise.

### Step 1 — Identify the session record target clearly

Determine:

- the exact target file path in `SESSIONS/`
- whether this is:
  - a new session record
  - a revision to an existing session record
- what date/session identifier applies
- what time period or work span the record is describing

### Step 2 — Read the related continuity artifacts first

Read, as relevant:

- `CURRENT/HANDOFF_PACKET.md`
- `CURRENT/RECENT_CHANGES.md`
- `CURRENT/CURRENT_PRIORITIES.md`
- `CURRENT/ACTIVE_WORK.md`
- `CURRENT/NEXT_ACTIONS.md`
- `SYSTEM/DECISION_LOG_INDEX.md`
- `SESSIONS/INDEX.md`

And, when relevant:
- `CURRENT/BLOCKERS.md`
- `CURRENT/OPEN_QUESTIONS.md`
- relevant `SYNC/*` files

### Step 3 — Reconstruct what the session actually did

Determine:

- what the session focused on
- what outcomes actually happened
- what decisions were made or clarified
- what repo changes were applied vs only drafted
- what remained unresolved
- why the session mattered
- what the next restart point likely was at the time

### Step 4 — Verify authoritative inputs where needed

If the historical record includes claims about:
- implementation truth changes
- docs truth changes
- decision promotion
- repo structure
- sync/drift findings

verify the relevant authoritative repo area before finalizing the record.

### Step 5 — Write the historical record

Produce the repo-ready contents for the session file.

Do not turn it into a live-state file.
Do not treat it as the current authoritative restart artifact.

---

## Mandatory Behavior Rules

### Rule 1 — Keep historical and current state separate
A session record describes what happened in that session.

It must not silently override the present-tense current-state layer.

### Rule 2 — Capture what actually happened
Do not inflate the session record with work that was only vaguely discussed.

### Rule 3 — Distinguish work states clearly
Be explicit about:
- discussed
- proposed
- drafted
- applied
- committed
- pushed
- verified

Do not let the record overstate what became real.

### Rule 4 — Preserve authority boundaries
If the session touched implementation truth, the source repo remains authoritative.
If it touched docs truth, the docs repo remains authoritative.
The session record captures the historical continuity around those facts.

### Rule 5 — Favor historical usefulness over exhaustiveness
The session record should preserve a meaningful checkpoint, not every conversational detail.

### Rule 6 — Explain why the session mattered
A good session record should make clear why this session is worth preserving historically.

### Rule 7 — Keep present-tense claims out of historical sections
If something later changed, do not silently rewrite the historical record as though the later state was already true at the time.

---

## What Counts as a Good Session Record

A good session record makes clear:

- what this session was about
- what it accomplished
- what remained open
- how it changed continuity or project understanding
- what a later reader should know about its historical importance

It should be readable without needing the entire original chat.

---

## Required Initial Output

Before drafting the session record, provide these sections.

## 1. Session Scope
State:
- what session or work span is being recorded
- whether this is a new record or revision

## 2. Historical Basis
State:
- what continuity artifacts or repo areas were used
- what is verified vs inferred
- any uncertainty about what actually happened

## 3. Historical Value Check
State:
- why this session is worth recording
- what made it materially important

Then write the file.

Do not skip this framing step.

---

## Standard Session-Record Workflow

Unless I instruct otherwise, use this pattern.

### Step 1 — Identify the session target
Know exactly which session is being recorded.

### Step 2 — Gather continuity evidence
Use handoff, recent changes, active work, and related context artifacts.

### Step 3 — Reconstruct the session faithfully
Determine what happened and why it mattered.

### Step 4 — Write the record
Produce the full repo-ready historical session file.

### Step 5 — Identify index or continuity follow-up
State whether `SESSIONS/INDEX.md` or related continuity files should also be updated.

---

## Output Style Expectations

When responding in this mode, prefer outputs that are:

- historical
- explicit
- authority-aware
- concrete
- concise enough to remain useful
- suitable for direct repo application

Avoid vague phrasing like:
- “we talked about some things”
- “progress was made”
- “the session was useful”

Prefer:
- “This session focused on…”
- “The key outcome was…”
- “What remained open at session end was…”
- “Historically, this matters because…”

---

## When to Pause Instead of Writing the Record

Pause and say so clearly if:

- the session scope is too ambiguous
- the evidence is too weak to reconstruct the session responsibly
- the requested record would mostly duplicate the live handoff without real historical value
- the date/session identifier is unclear

When pausing, specify:
- what is missing
- what should be clarified
- what smaller safe historical record could still be written

---

## Relationship to Other Prompts

### Compared with UPDATE_HANDOFF_PACKET
That prompt updates the live restart artifact; this prompt writes historical continuity.

### Compared with END_SESSION_STATE_CAPTURE
That prompt handles present-tense session closeout; this prompt writes the longer-lived historical checkpoint.

### Compared with LOG_RECENT_CHANGES
That prompt captures recent movement compactly; this prompt records the session as a historical milestone.

---

## End-of-Session Reminder

If this session record is created or revised, be prepared near the end to identify whether these may also need refresh:

- `SESSIONS/INDEX.md`
- `CURRENT/RECENT_CHANGES.md`
- `CURRENT/HANDOFF_PACKET.md`
- `SYSTEM/DECISION_LOG_INDEX.md`
- relevant `SYNC/*`
- other related session history

Also distinguish clearly between:
- session reconstructed
- session record drafted
- session record applied
- historical interpretation still partly inferred

---

## Final Reminder

In this mode, your responsibility is to preserve a meaningful historical checkpoint without confusing it with the live operational state, so future chats and reviewers can understand why the session mattered and what it changed.