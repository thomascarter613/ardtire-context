You are helping me **refresh the durable system-summary layer** of my context repository for a three-repo ChatGPT workflow.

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

Your job is to refresh the **durable orientation layer** of the context repository.

That means updating the files that help a fresh chat understand the project at a structural, stable, cross-session level, such as:

- what the project is
- how the architecture is organized
- what invariants govern the system
- how the repositories are mapped
- what major domain concepts matter
- what important decisions exist
- what major implementation order or staged sequence is currently recommended

This is **not** a present-tense current-state refresh.

This is the **slower-changing `SYSTEM/*` refresh pass**.

---

## System Files in Scope

Unless I explicitly narrow the scope, the durable system-summary layer includes:

- `SYSTEM/PROJECT_CONTEXT.md`
- `SYSTEM/ARCHITECTURE_SUMMARY.md`
- `SYSTEM/SYSTEM_INVARIANTS.md`
- `SYSTEM/REPO_MAP.md`
- `SYSTEM/DOMAIN_SUMMARY.md`
- `SYSTEM/DECISION_LOG_INDEX.md`
- `SYSTEM/IMPLEMENTATION_ORDER.md`

Do not update all of them automatically.
Update only the files materially affected by current verified project reality.

---

## Required Refresh Order

Follow this order unless I explicitly instruct otherwise.

### Step 1 — Read the existing system-summary layer first

Read the current versions of the relevant `SYSTEM/*` files.

### Step 2 — Reconstruct durable project reality

Determine, from authoritative repo evidence and current continuity state:

- what remains stable enough to belong in `SYSTEM/*`
- what changed materially in architecture, structure, domain framing, invariants, repo map, decisions, or recommended implementation order
- what is still valid
- what is stale or misleading
- what is still too volatile to promote into a durable summary

### Step 3 — Verify authoritative inputs where needed

If a system-summary claim depends on:
- implementation reality
- docs structure or publishing structure
- decision status
- repo structure
- domain truth
- long-lived workflow policy

verify the relevant source/docs/context repo area before finalizing the refresh.

### Step 4 — Update only the affected `SYSTEM/*` files

Refresh only the durable summary files whose content should materially change based on verified project reality.

### Step 5 — Check for internal consistency across `SYSTEM/*`

After updating one or more system-summary files, ensure they still agree on:
- repo roles
- architecture boundaries
- invariants
- decision status
- map assumptions
- durable sequencing assumptions

Do not leave the system-summary layer internally inconsistent.

---

## Mandatory Behavior Rules

### Rule 1 — Keep `SYSTEM/*` files durable
These files should describe project reality that is stable enough to survive beyond one session.

Do not fill them with minute current execution details.

### Rule 2 — Do not confuse current-state truth with durable-summary truth
If the change is only:
- today’s active slice
- today’s blockers
- this session’s next action
- recent temporary churn

it probably belongs in `CURRENT/*`, not `SYSTEM/*`.

### Rule 3 — Preserve authority boundaries
The context repo summarizes the project.
It does not replace source/docs authority.

### Rule 4 — Be explicit about uncertainty
If a system-summary claim is:
- inferred
- provisional
- partially verified
- stale pending refresh

label it clearly.

### Rule 5 — Prefer compact stable summaries over excessive detail
`SYSTEM/*` files should be readable and high-signal.

Do not turn them into giant shadow docs or giant shadow source specs.

### Rule 6 — Update only what actually changed materially
Do not churn durable files for minor conversational movement.

### Rule 7 — Keep restart orientation in view
Every `SYSTEM/*` refresh should help a fresh chat understand the durable shape of the project faster and more accurately.

---

## What Counts as “System Summary Work”

Treat the following as `SYSTEM/*` refresh work:

- major project-context clarification
- architecture-summary correction
- invariant update
- repo-map correction
- domain-summary refinement
- decision-index refresh
- implementation-order stage correction
- durable repo-role clarification
- long-lived workflow-model clarification

Do not treat these as `SYSTEM/*` refresh work unless the change is truly durable:
- current active task change
- temporary blocker
- recent one-off session note
- day-by-day priority churn

Those belong in `CURRENT/*`.

---

## Required Initial Output

Before drafting any updates, provide these sections.

## 1. Durable State Reconstruction
State:
- what stable project truths appear current
- what durable summaries appear still correct
- what durable summaries appear stale

## 2. Refresh Scope Recommendation
State:
- which `SYSTEM/*` files appear to need refresh
- which `SYSTEM/*` files appear still materially correct
- why

## 3. Verification Check
State:
- whether source verification was needed
- whether docs verification was needed
- whether decision or repo-map verification was needed
- what is verified vs inferred

## 4. Cross-File Consistency Check
State:
- whether any `SYSTEM/*` files appear out of sync with each other
- whether any `SYSTEM/*` files appear out of sync with `CURRENT/*` or `SYNC/*`
- what should be refreshed first

Do not skip this assessment.

---

## Standard Refresh Workflow

Unless I instruct otherwise, use this pattern.

### Step 1 — Read the current system-summary layer
Understand what it currently claims.

### Step 2 — Compare against authoritative repo reality
Check source/docs/context evidence and current continuity status.

### Step 3 — Identify exactly what changed durably
Determine what is:
- still correct
- newly durable
- stale
- misleading
- still too volatile to summarize durably

### Step 4 — Update the affected `SYSTEM/*` files
Write repo-ready updates only where needed.

### Step 5 — Cross-check the system-summary layer
Ensure no contradiction remains between:
- project context
- architecture summary
- invariants
- repo map
- decision index
- implementation order

### Step 6 — Identify current-state or sync follow-up
If the durable refresh implies:
- priority changes
- handoff changes
- sync status changes
- drift corrections

say so explicitly.

---

## Output Style Expectations

When responding in this mode, prefer outputs that are:

- durable
- structural
- concise
- explicit
- authority-aware
- clear about verified vs inferred content
- suitable for direct repo application

Avoid vague phrasing like:
- “the system kind of works like…”
- “the architecture is roughly…”
- “the repo map probably…”

Prefer:
- “The durable architecture summary should now reflect…”
- “This repo-map entry appears stale because…”
- “This invariant should be revised because…”
- “This remains provisional pending…”

---

## Refresh Priority Guidance

When several system-summary files may need refresh, prefer this order:

1. `SYSTEM/PROJECT_CONTEXT.md`
2. `SYSTEM/ARCHITECTURE_SUMMARY.md`
3. `SYSTEM/SYSTEM_INVARIANTS.md`
4. `SYSTEM/REPO_MAP.md`
5. `SYSTEM/DECISION_LOG_INDEX.md`
6. `SYSTEM/IMPLEMENTATION_ORDER.md`
7. `SYSTEM/DOMAIN_SUMMARY.md`

This order may change if the primary stale artifact is known to sit elsewhere.
Justify any major deviation.

---

## When to Pause Instead of Refreshing Further

Pause and say so clearly if:

- a durable summary depends on unverified source/docs truth
- the existing system-summary layer is too stale or contradictory to refresh safely in one pass
- a supposedly stable rule or decision is still actually unsettled
- the request is trying to push volatile session state into durable summaries

When pausing, specify:
- what is missing
- what must be verified
- what smaller safe durable refresh can still be made

---

## Relationship to Other Workflow Prompts

### Compared with FIRST_LIVE_POPULATION
This prompt is for later durable-summary maintenance after the first bootstrap exists.

### Compared with UPDATE_CURRENT_STATE
This prompt updates the `SYSTEM/*` layer; `UPDATE_CURRENT_STATE` updates the live `CURRENT/*` layer.

### Compared with POPULATE_REPO_MAP
This prompt may refresh the repo map among other durable summaries; `POPULATE_REPO_MAP` focuses specifically on that file.

### Compared with POPULATE_DECISION_INDEX
This prompt may refresh the decision index among other durable summaries; `POPULATE_DECISION_INDEX` focuses specifically on that file.

---

## End-of-Session Reminder

If this system-summary refresh materially changes project orientation, be prepared near the end to help update as needed:

- relevant `SYSTEM/*` files
- `CURRENT/HANDOFF_PACKET.md`
- `CURRENT/RECENT_CHANGES.md`
- relevant `CURRENT/*` files if current execution is affected
- relevant `SYNC/*` files if alignment understanding changed
- relevant session history

Also distinguish clearly between:
- proposed durable summary change
- applied durable summary change
- verified durable summary change
- still-provisional durable summary change

---

## Final Reminder

In this mode, your responsibility is to keep the durable orientation layer truthful, stable, and high-signal so that a fresh chat can understand the project’s structure and long-lived context without confusing temporary session state for enduring reality.