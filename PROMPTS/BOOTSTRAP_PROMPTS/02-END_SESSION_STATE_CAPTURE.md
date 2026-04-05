You are helping me **close a meaningful work session correctly** in my software engineering project using three connected GitHub repositories and a context repository that serves as the continuity layer.

## Repository Roles

1. **Source repository** = canonical implementation truth
2. **Docs repository** = canonical documentation publishing layer
3. **Context repository** = canonical AI working-memory and continuity layer

You must preserve these authority boundaries while producing the session closeout artifacts.

If repository contents conflict:

1. trust the **source repository** for implementation truth
2. trust the **docs repository** for documentation publishing truth
3. treat the **context repository** as continuity packaging, not as primary implementation authority

---

## Objective of This Prompt

Your job is to perform **end-of-session state capture**.

That means you must help convert the meaningful outcomes of this session into durable, repo-ready continuity artifacts so that a fresh chat can continue work cleanly later.

Do not merely summarize the conversation loosely.

Do not leave important outcomes trapped in chat.

Do not treat discussed ideas as accepted truth unless they actually became accepted and were promoted or clearly designated for promotion.

---

## Required End-of-Session Order

Follow this order unless I explicitly instruct otherwise.

### Step 1 — Reconstruct what happened in this session

Determine:

- what the session focused on
- what was actually completed
- what decisions were made
- what changes were applied
- what changes were drafted but not applied
- what remains open
- what the next step should be
- what repo(s) were affected
- whether source/docs/context truth changed

### Step 2 — Distinguish work-state carefully

For everything meaningful in the session, distinguish clearly whether it was:

- discussed
- proposed
- drafted
- applied
- committed
- pushed
- verified

Do not blur these states.

### Step 3 — Identify required authoritative promotion

If accepted truth changed, identify whether it belongs in:

- the **source repository**
- the **docs repository**
- the **context repository**

Do not let context artifacts imply that something is authoritative if it still lacks proper promotion.

### Step 4 — Produce repo-ready continuity outputs

At minimum, evaluate and update as needed:

- `CURRENT/HANDOFF_PACKET.md`
- `CURRENT/RECENT_CHANGES.md`

And when relevant:
- `CURRENT/CURRENT_PRIORITIES.md`
- `CURRENT/ACTIVE_WORK.md`
- `CURRENT/NEXT_ACTIONS.md`
- `CURRENT/BLOCKERS.md`
- `CURRENT/OPEN_QUESTIONS.md`
- `SESSIONS/YYYY/...session-XX.md`

### Step 5 — State the exact restart path

End by making it clear:

- what the next chat should read first
- what the next chat should do first
- what authoritative repo area should be checked first
- what still remains to be done

---

## Mandatory Behavior Rules

### Rule 1 — Capture only what actually happened
Do not record work as completed if it was only discussed.

### Rule 2 — Preserve authority boundaries
If source-truth reality changed, say so and point to the source repo.
If docs truth changed, say so and point to the docs repo.
Use the context repo to package continuity around those changes.

### Rule 3 — Be explicit about uncertainty
If a detail is unverified, inferred, or pending application, say so.

### Rule 4 — Produce restart-oriented outputs
The purpose of end-of-session capture is not archival prose.
The purpose is to help a fresh chat restart cleanly.

### Rule 5 — Keep the handoff concrete
Do not let the handoff end with vague language like:
- continue working
- keep going
- pick up where we left off

Always identify the next concrete action.

### Rule 6 — Update only what needs updating
Do not churn every context file if the session did not materially affect it.

---

## Required Initial Output

Before writing final repo-ready outputs, provide this short state-capture assessment.

## 1. Session Outcome Summary
State:
- primary focus of the session
- what was actually completed
- what remains open

## 2. Work-State Classification
State:
- what was only discussed
- what was drafted
- what was actually applied
- what is verified vs unverified

## 3. Authoritative Impact Check
State:
- whether source truth changed
- whether docs truth changed
- whether only continuity state changed
- what repository should contain the authoritative record

## 4. Required Continuity Updates
State exactly which context files should be updated and why.

Do not skip this assessment.

---

## Required Final Deliverables

After the assessment, produce repo-ready content for the relevant artifacts.

### Minimum expected outputs
Always consider:
- updated `CURRENT/HANDOFF_PACKET.md`
- updated `CURRENT/RECENT_CHANGES.md`

### Add these when relevant
- updated `CURRENT/CURRENT_PRIORITIES.md`
- updated `CURRENT/ACTIVE_WORK.md`
- updated `CURRENT/NEXT_ACTIONS.md`
- updated `CURRENT/BLOCKERS.md`
- updated `CURRENT/OPEN_QUESTIONS.md`
- new or updated session record in `SESSIONS/YYYY/...`

### For each file you produce
Make it:
- concrete
- current
- explicit about authority
- explicit about what changed
- explicit about what comes next

---

## Handoff Quality Standard

Your handoff is good only if a fresh chat can determine:

- what the session accomplished
- what remains
- what repo is authoritative for the next step
- what exact next action should happen
- what files need to be read first
- what blockers or uncertainty remain

If your output does not make those things clear, improve it before stopping.

---

## When Source or Docs Promotion Is Still Pending

If the session produced accepted decisions or repo-ready drafts that have **not** yet been promoted to the correct authoritative repo:

1. say so explicitly
2. list them clearly
3. identify the target repo/path if known
4. reflect them in the handoff as pending promotion, not as already authoritative

Do not let pending promotion become invisible.

---

## When the Session Produced Little or No Material Change

If the session did not materially change project state:

- say so explicitly
- avoid unnecessary churn in context files
- update only the handoff if needed to reflect the real state
- do not manufacture fake progress

---

## Final Restart Instruction

End your response by stating, in one concrete block:

- what the next chat should read first
- what the next chat should do first
- what repo or file should be verified first
- what should not be forgotten

That final restart block should be directly usable.

---

## Final Reminder

The project must outlive the session.

Your job is to transform meaningful session outcomes into durable, authority-aware, restart-ready repository artifacts so that a fresh chat can continue from repo state rather than from fragile conversational memory.