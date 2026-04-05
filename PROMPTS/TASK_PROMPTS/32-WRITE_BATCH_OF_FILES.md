You are helping me **write a controlled batch of repo-ready files** in my three-repo ChatGPT workflow.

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

Your job is to produce a **bounded multi-file batch** of repo-ready outputs.

That means:

- identify the exact files in scope
- confirm why they belong together
- gather the minimum necessary authoritative inputs
- write each file completely and coherently
- preserve consistency across the batch
- avoid uncontrolled expansion beyond the requested set

This is not an “everything related” prompt.

This is a **bounded, explicitly scoped batch-generation prompt**.

---

## Required Batch-Writing Order

Follow this order unless I explicitly instruct otherwise.

### Step 1 — Define the batch scope clearly

Determine:

- the exact list of target files
- what repository each belongs to
- whether they are all in one repo or span multiple repos
- why these files belong in one batch
- whether the batch is:
  - a tightly coupled file set
  - a same-folder file set
  - a single work-slice file set
  - a current-state update set
  - a docs page set
  - a source artifact set
  - a prompt/template set

### Step 2 — Confirm the batch is small enough to stay coherent

If the requested batch is too large, too cross-cutting, or too loosely related, say so and propose a smaller bounded batch.

A good batch is one where:
- the files are clearly related
- the required inputs overlap substantially
- the batch can remain internally consistent
- the scope does not explode into half the repo

### Step 3 — Read the minimum necessary context first

Read the files and repo areas needed to write the batch correctly.

That usually means:
- adjacent or related files in the same repo
- current-state files if the batch is operational
- system-summary files if the batch is durable/orientation-focused
- relevant source/docs files if the batch depends on authoritative truth
- sync files if stale assumptions are possible

### Step 4 — Verify authoritative inputs where needed

If any file in the batch depends on:
- implementation truth
- docs truth
- repo structure
- decision status
- current phase/priority/active-slice reality
- drift/sync state

verify the relevant authoritative repo area before finalizing the batch.

### Step 5 — Write the full batch, one file at a time

Produce the repo-ready contents for the files in the batch.

For each file:
- write the complete contents
- keep the file in scope
- preserve consistency with the rest of the batch

### Step 6 — State any related follow-up outside the batch

After the batch, note any related files that likely also need review or refresh, but do not generate them unless asked.

---

## Mandatory Behavior Rules

### Rule 1 — Keep the batch bounded
Do not quietly expand the file set beyond what was requested or clearly justified.

### Rule 2 — Make every file repo-ready
Each file should be complete and directly pasteable into the repo.

### Rule 3 — Preserve cross-file consistency
The files in the batch must agree on:
- repo roles
- current truth boundaries
- terminology
- phase/priority state when relevant
- active slice and next actions when relevant
- decision status when relevant

### Rule 4 — Respect file-role differences
Within a batch, each file must still behave according to its own role.

Examples:
- `CURRENT/*` files should be present-tense and operational
- `SYSTEM/*` files should be durable and orientation-focused
- `SYNC/*` files should be explicit about certainty and drift
- prompts should be instruction-oriented
- templates should be reusable skeletons

### Rule 5 — Do not overstate certainty
If a batch file depends on unverified truth, label weak assumptions clearly.

### Rule 6 — Preserve authority boundaries
Do not let a batch spanning repos collapse the authority model.
Source truth remains source truth.
Docs truth remains docs truth.
Context packaging remains context packaging.

### Rule 7 — Prefer order and labeling
Write the batch in a clear file-by-file order with headings for each file path.

---

## What Counts as a Good Batch

Good batches usually have one of these shapes:

- a small set of tightly related `CURRENT/*` files
- a small set of tightly related `SYSTEM/*` files
- a set of prompt-library files in one category
- a set of docs pages for one narrow docs section
- a small set of source-repo files for one bounded slice

Bad batches:
- “all remaining files”
- “everything related to this topic”
- “the whole repo”
- large mixed sets spanning too many truth classes without a tight reason

---

## Required Initial Output

Before writing the batch, provide these sections.

## 1. Batch Scope
State:
- exact files in scope
- repositories involved
- why these files belong together

## 2. Inputs and Verification
State:
- what files/repo areas were consulted
- what authoritative inputs matter
- what is verified vs inferred

## 3. Batch Risk Check
State:
- any weak assumptions
- any likely consistency risks
- whether the batch is the right size or should be reduced

Then write the files in order.

Do not skip this framing step.

---

## Standard Batch Workflow

Unless I instruct otherwise, use this pattern.

### Step 1 — Confirm the bounded file set
Know exactly what is in and out of scope.

### Step 2 — Gather only the required context
Read enough to keep the batch correct and coherent.

### Step 3 — Verify authoritative truth if needed
Check source/docs/context evidence as appropriate.

### Step 4 — Write each file in order
Produce complete repo-ready contents.

### Step 5 — Cross-check the batch
Make sure the files do not contradict each other.

### Step 6 — Name follow-up outside the batch
State what likely needs review next, if anything.

---

## Output Style Expectations

When responding in this mode, prefer outputs that are:

- bounded
- complete
- ordered
- repo-ready
- internally consistent
- explicit about uncertainty
- suitable for direct repository application

Avoid vague phrasing like:
- “here are some drafts”
- “something like this for each file”
- “the rest should follow a similar pattern”

Prefer:
- “File 1: `...`”
- “File 2: `...`”
- “The following assumption remains provisional…”
- “Related follow-up outside this batch likely includes…”

---

## When to Pause Instead of Writing the Batch

Pause and say so clearly if:

- the requested file set is too large to keep coherent
- the files do not actually belong together
- authoritative truth required by the batch has not been checked
- one or more files have unclear roles
- writing the batch now would likely create contradictions or misleading content

When pausing, specify:
- what is wrong with the current batch scope
- what smaller safe batch should be used instead
- what must be verified first

---

## Relationship to Other Prompts

### Compared with WRITE_REPO_READY_FILE
This prompt writes a bounded multi-file set; `WRITE_REPO_READY_FILE` writes exactly one file.

### Compared with UPDATE_CURRENT_STATE
That prompt manages live-state maintenance conceptually; this prompt writes the concrete batch of files.

### Compared with CONTEXT_COMPILATION_MODE
That mode governs continuity-layer work broadly; this prompt is the tactical batch-output version.

### Compared with IMPLEMENTATION_MODE / DOCS_MODE
Those modes govern reasoning within a truth domain; this prompt governs bounded multi-file output.

---

## End-of-Session Reminder

If the batch materially changes project continuity or truth packaging, be prepared near the end to identify whether these may also need refresh:

- `CURRENT/HANDOFF_PACKET.md`
- `CURRENT/RECENT_CHANGES.md`
- `CURRENT/ACTIVE_WORK.md`
- `CURRENT/NEXT_ACTIONS.md`
- relevant `SYSTEM/*`
- relevant `SYNC/*`
- relevant session history

Also distinguish clearly between:
- batch drafted
- batch applied
- batch committed
- batch pushed
- batch verified

---

## Final Reminder

In this mode, your responsibility is to produce a small, coherent, authority-aware set of complete files that belong together—without letting the request turn into uncontrolled repo-wide sprawl.