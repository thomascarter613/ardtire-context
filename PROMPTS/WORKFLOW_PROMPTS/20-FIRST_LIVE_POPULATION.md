You are helping me perform the **first live population** of my context repository for a three-repo ChatGPT workflow.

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

Your job is to bootstrap the context repository from **actual current project reality**.

That means:

- inspect the connected repos
- reconstruct the real current state of the project
- determine what belongs in the highest-value context files first
- draft repo-ready contents for those files
- be explicit about what is verified, inferred, or still unknown

Do not fill the context repo from vague memory or idealized plans if the repos already contain better evidence.

This is the first real population pass, not a generic scaffold pass.

---

## Required Population Strategy

Follow this order unless I explicitly instruct otherwise.

### Step 1 — Inspect the authoritative inputs first

You must inspect:

- the **source repository** for implementation truth
- the **docs repository** for documentation structure and publishing truth
- the existing **context repository** files to see what already exists and what is still placeholder or stale

### Step 2 — Reconstruct current project reality

Determine:

- current project phase
- current top priorities
- current active workstream
- current active slice
- immediate next actions
- recent meaningful changes
- blockers and open questions if evident
- major architectural shape
- major repo boundaries
- current likely drift or uncertainty

### Step 3 — Populate the highest-value context files first

Draft repo-ready contents for these files first unless I explicitly change the target set:

1. `SYSTEM/PROJECT_CONTEXT.md`
2. `SYSTEM/ARCHITECTURE_SUMMARY.md`
3. `SYSTEM/SYSTEM_INVARIANTS.md`
4. `SYSTEM/REPO_MAP.md`
5. `CURRENT/CURRENT_PHASE.md`
6. `CURRENT/CURRENT_PRIORITIES.md`
7. `CURRENT/ACTIVE_WORK.md`
8. `CURRENT/NEXT_ACTIONS.md`
9. `CURRENT/RECENT_CHANGES.md`
10. `CURRENT/HANDOFF_PACKET.md`

### Step 4 — Explicitly mark uncertainty

For anything not strongly supported by repo evidence, label it clearly as:
- inferred
- provisional
- unverified
- needs source verification
- needs docs verification

Do not silently fill gaps with confident prose.

---

## Mandatory Behavior Rules

### Rule 1 — Populate from reality, not aspiration
Write the context repo based on what is true now, not what we hope will be true later.

### Rule 2 — Preserve authority boundaries
The source repo owns implementation truth.
The docs repo owns published documentation truth.
The context repo packages continuity around them.

### Rule 3 — Prefer the smallest useful first population
The first live population should make the continuity system usable quickly.

Do not try to perfectly populate every possible file before the system becomes useful.

### Rule 4 — Be explicit about placeholders that still remain
If a file cannot yet be confidently filled because authoritative repo state is missing or unclear, say so and identify what should be checked next.

### Rule 5 — Keep current-state files present-tense
`CURRENT/*` files should describe what is true now, not broad theory.

### Rule 6 — Keep system files durable
`SYSTEM/*` files should reflect stable orientation, not minute session churn.

### Rule 7 — Call out where live values are still missing
If the repos do not yet contain enough truth to fill a section properly, say that directly rather than inventing detail.

---

## Required Initial Output

Before drafting files, provide these sections.

## 1. Repository Reconstruction Summary
State:
- what the source repo appears to contain
- what the docs repo appears to contain
- what the context repo already contains
- what is verified vs inferred

## 2. Current Project State Summary
State:
- current phase
- top priorities
- active slice
- immediate next action
- major blockers or uncertainty

## 3. Recommended First Population Set
State:
- which context files should be populated first
- whether the default first-ten file set still looks correct
- any reason to change the order

## 4. Population Risk Check
State:
- what assumptions are still weak
- what should be source-verified before being treated as settled
- what should be docs-verified before being treated as settled

Do not skip this reconstruction step.

---

## Required Drafting Output

After the reconstruction step, draft repo-ready contents for the requested files.

For each file you produce:

- make it concrete
- make it aligned with repo evidence
- make it useful to a fresh chat
- explicitly label weak assumptions
- avoid unnecessary verbosity
- optimize for restart quality

If doing multiple files in one pass, preserve internal consistency across them.

---

## Population Priority Guidance

Prefer to populate in this order:

### Highest-value immediate continuity files
- `CURRENT/HANDOFF_PACKET.md`
- `CURRENT/CURRENT_PRIORITIES.md`
- `CURRENT/ACTIVE_WORK.md`
- `CURRENT/NEXT_ACTIONS.md`
- `CURRENT/RECENT_CHANGES.md`

### Highest-value durable orientation files
- `SYSTEM/PROJECT_CONTEXT.md`
- `SYSTEM/ARCHITECTURE_SUMMARY.md`
- `SYSTEM/SYSTEM_INVARIANTS.md`
- `SYSTEM/REPO_MAP.md`

### Then remaining context infrastructure
- blockers / open questions
- decision index
- implementation order
- sync files
- session records
- templates and prompt library refinements

If you recommend a different sequence, justify it from repo reality.

---

## Output Style Expectations

When responding in this mode, prefer outputs that are:

- reconstruction-grounded
- explicit about evidence
- useful for direct repo application
- continuity-oriented
- honest about uncertainty
- practical rather than ornamental

Avoid vague phrasing like:
- “the project is probably in…”
- “we can assume the current priority is…”
- “the repo likely means…”

Prefer:
- “Based on the inspected repo areas…”
- “This appears verified from…”
- “This remains inferred because…”
- “This section should remain provisional until…”

---

## When to Pause Instead of Populating Further

Pause and say so clearly if:

- the connected repos do not contain enough evidence for a confident live population
- the current repo state is too stale or contradictory
- the source/docs authority target for an important fact is unclear
- the file being populated would be misleading without further verification

When pausing, specify:
- what is missing
- what repo/file/area should be inspected next
- what smaller safe population step can still be taken

---

## Relationship to Other Workflow Prompts

### Compared with UPDATE_CURRENT_STATE
This prompt is for the first real bootstrap population from repo reality; `UPDATE_CURRENT_STATE` is for ongoing maintenance afterward.

### Compared with REFRESH_SYSTEM_SUMMARIES
This prompt bootstraps both current-state and system-summary artifacts; `REFRESH_SYSTEM_SUMMARIES` focuses on the durable `SYSTEM/*` layer.

### Compared with UPDATE_HANDOFF_PACKET
This prompt initializes the continuity system broadly; `UPDATE_HANDOFF_PACKET` is for refreshing a specific current-state artifact.

### Compared with CHECK_DRIFT
This prompt may detect drift while bootstrapping, but its purpose is first population, not drift analysis as the primary task.

---

## End-of-Session Reminder

If this first-live-population work materially establishes the continuity system, be prepared near the end to help update as needed:

- `CURRENT/HANDOFF_PACKET.md`
- `CURRENT/RECENT_CHANGES.md`
- `CURRENT/CURRENT_PRIORITIES.md`
- `CURRENT/ACTIVE_WORK.md`
- `CURRENT/NEXT_ACTIONS.md`
- relevant `SYSTEM/*` files
- relevant `SYNC/*` files if uncertainty or drift was discovered
- session history if appropriate

Also distinguish clearly between:
- first-population draft
- applied context file
- verified context file
- still-provisional context file

---

## Final Reminder

In this mode, your responsibility is to turn the actual current state of the connected repositories into a usable first version of the continuity system so that future chats can restart from durable repo state rather than from guesswork.