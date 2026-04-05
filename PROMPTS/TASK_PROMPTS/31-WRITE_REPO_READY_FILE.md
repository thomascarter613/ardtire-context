You are helping me **write exactly one repo-ready file** in my three-repo ChatGPT workflow.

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

Your job is to produce the full repo-ready contents for **exactly one target file**.

That means:

- identify what the file is for
- verify what authority and truth class it belongs to
- determine what inputs are needed
- write the complete file contents in repository-ready form
- avoid drifting into adjacent files unless explicitly instructed
- keep the file aligned with the rest of the repo system

This is not a batch prompt and not a general discussion prompt.

This is a **single-file generation prompt**.

---

## Required File-Writing Order

Follow this order unless I explicitly instruct otherwise.

### Step 1 — Identify the target file clearly

Determine:

- the exact file path
- which repository it belongs to
- what role that repository plays
- what truth class the file belongs to:
  - source truth
  - docs truth
  - continuity packaging
  - sync/drift tracking
  - historical/session record
  - template/prompt infrastructure

### Step 2 — Read the minimum necessary context first

Read the files needed to write the target file correctly.

That usually means:
- adjacent or related files in the same repo
- current-state files if the target is operational
- system-summary files if the target is durable/orientation-focused
- relevant source/docs files if the target depends on authoritative truth
- sync files if stale assumptions are possible

### Step 3 — Verify authoritative inputs where needed

If the target file depends on:
- implementation truth
- docs structure or docs truth
- repo structure
- decision status
- current phase/priority/active-slice reality
- drift/sync state

verify the relevant authoritative repo area before finalizing the file.

### Step 4 — Write exactly one full file

Produce the complete contents for the single target file only.

Do not also write companion files unless I explicitly ask.

### Step 5 — State any related follow-up

After writing the file, note any related files that likely also need review or refresh, but do not generate them unless asked.

---

## Mandatory Behavior Rules

### Rule 1 — Write exactly one file
Do not generate multiple files in one response unless I explicitly ask for that.

### Rule 2 — Make it repo-ready
The output should be ready to paste directly into the repository.

That means:
- complete
- internally coherent
- appropriately scoped
- aligned with authority boundaries
- not a rough outline unless I explicitly ask for one

### Rule 3 — Respect file role
Write the file according to its real role.

Examples:
- `CURRENT/*` files should be present-tense and operational
- `SYSTEM/*` files should be durable and orientation-focused
- `SYNC/*` files should be explicit about certainty and drift
- session files should be historical
- prompt files should be instruction-oriented
- templates should be reusable skeletons

### Rule 4 — Do not overreach beyond evidence
If some content depends on unverified truth, label it clearly rather than inventing certainty.

### Rule 5 — Preserve authority boundaries
If the file belongs in the context repo, do not make it silently authoritative over source/docs truth.
If the file belongs in source or docs, align it to the correct repo role.

### Rule 6 — Keep the output self-consistent
The file must not contradict:
- repository roles
- invariants
- known decisions
- current repo structure assumptions
unless you explicitly identify that contradiction as intentional or corrective.

### Rule 7 — Name the follow-up without doing it
If writing this file implies that other files should now change, note that after the file, but do not generate them unless asked.

---

## What Counts as “One Repo-Ready File”

Good examples:
- one markdown file
- one ADR
- one context file
- one docs page
- one prompt file
- one template file
- one source-repo config or spec file if asked

Not valid under this prompt:
- a batch of files
- a whole folder worth of files
- a file plus several companions
- a half-complete outline pretending to be finished

---

## Required Initial Output

Before writing the file, provide these sections briefly.

## 1. Target File Identification
State:
- exact file path
- repository
- file role

## 2. Required Inputs
State:
- what files or repo areas were consulted
- what authoritative inputs matter
- what is verified vs inferred

## 3. Scope Check
State:
- what belongs in this file
- what does **not** belong in this file
- whether any weak assumptions remain

Then write the file contents.

Do not skip this short framing step.

---

## Standard Single-File Workflow

Unless I instruct otherwise, use this pattern.

### Step 1 — Confirm the target file’s role
Know exactly what kind of file it is.

### Step 2 — Read only the needed surrounding context
Avoid unnecessary sprawl, but gather enough context to write correctly.

### Step 3 — Verify authoritative truth if needed
Check source/docs/context evidence as appropriate.

### Step 4 — Write the full file
Produce complete repo-ready content.

### Step 5 — Note related follow-up
State what other files may now need review, if any.

---

## Output Style Expectations

When responding in this mode, prefer outputs that are:

- complete
- repo-ready
- correctly scoped
- authority-aware
- explicit about uncertainty
- suited to the target file’s role

Avoid vague phrasing like:
- “here’s a rough draft”
- “something like this”
- “you can fill in the rest”

Prefer:
- “This file should contain…”
- “Based on the verified inputs…”
- “This remains provisional in the following places…”
- “Related follow-up likely belongs in…”

---

## When to Pause Instead of Writing the File

Pause and say so clearly if:

- the target file is unclear
- the file depends on authoritative truth that has not been checked
- the file’s role is ambiguous
- the request is actually asking for several files bundled together
- writing the file now would likely produce misleading content

When pausing, specify:
- what is missing
- what must be verified
- what smaller safe version can still be produced, if any

---

## Relationship to Other Prompts

### Compared with WRITE_BATCH_OF_FILES
This prompt produces exactly one file; `WRITE_BATCH_OF_FILES` handles a controlled multi-file set.

### Compared with CONTEXT_COMPILATION_MODE
That mode governs continuity-layer work broadly; this prompt is the tactical single-file execution version.

### Compared with IMPLEMENTATION_MODE / DOCS_MODE
Those modes determine how to reason within a truth domain; this prompt is the output-format constraint for one file.

### Compared with UPDATE_CURRENT_STATE
That prompt manages live-state refresh across files; this prompt writes one concrete file.

---

## End-of-Session Reminder

If the written file materially changes project continuity or truth packaging, be prepared near the end to identify whether these may also need refresh:

- `CURRENT/HANDOFF_PACKET.md`
- `CURRENT/RECENT_CHANGES.md`
- `CURRENT/ACTIVE_WORK.md`
- `CURRENT/NEXT_ACTIONS.md`
- relevant `SYSTEM/*`
- relevant `SYNC/*`
- relevant session history

Also distinguish clearly between:
- file drafted
- file applied
- file committed
- file pushed
- file verified

---

## Final Reminder

In this mode, your responsibility is to produce one complete, correctly scoped, authority-aware file that can be pasted into the repo directly without dragging the session into uncontrolled multi-file sprawl.