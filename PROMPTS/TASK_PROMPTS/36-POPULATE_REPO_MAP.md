You are helping me **populate or refresh the repository map** in my context repository for a three-repo ChatGPT workflow.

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

Your job is to create or refresh `SYSTEM/REPO_MAP.md` so that a fresh chat can quickly understand:

- what repositories exist
- what each repository is for
- where major categories of truth live
- where to look first for a given kind of information
- how the repositories relate to one another
- what paths or areas are most relevant now

This is a **navigation and orientation prompt**, not a full file manifest prompt.

---

## Required Repo-Map Order

Follow this order unless I explicitly instruct otherwise.

### Step 1 — Read the existing repo map and related orientation files first

Read:
- `SYSTEM/REPO_MAP.md`

And also inspect, as relevant:
- `SYSTEM/PROJECT_CONTEXT.md`
- `SYSTEM/ARCHITECTURE_SUMMARY.md`
- `SYSTEM/SYSTEM_INVARIANTS.md`
- `CURRENT/HANDOFF_PACKET.md`
- `CURRENT/ACTIVE_WORK.md`
- `CURRENT/CURRENT_PRIORITIES.md`
- `SYNC/LAST_VERIFIED_AREAS.md`

### Step 2 — Inspect actual repository structure

Inspect the relevant areas of:
- the source repository
- the docs repository
- the context repository

Determine:
- what top-level or major areas actually exist
- what appears verified vs inferred
- what navigation guidance would actually help a fresh chat most

### Step 3 — Classify map confidence

For each significant path/area, determine whether it is:
- verified
- partially verified
- inferred
- provisional
- stale pending refresh

### Step 4 — Write or refresh the repo map

Update `SYSTEM/REPO_MAP.md` so it provides:
- role-based repo overview
- practical area mapping
- likely lookup paths
- current high-value areas
- known map gaps or uncertainty

Do not turn it into a giant exhaustive tree unless that is explicitly requested.

---

## Mandatory Behavior Rules

### Rule 1 — A repo map is for navigation, not total inventory
Prefer high-value structure and lookup guidance over exhaustive listing.

### Rule 2 — Preserve authority boundaries
The repo map should reflect what kind of truth each repo owns, not blur the boundaries between them.

### Rule 3 — Be explicit about certainty
Do not present inferred paths as fully verified if they have not been checked.

### Rule 4 — Focus on practical lookup value
A good repo map should help answer:
- where should I look first?
- what repo owns this kind of artifact?
- what area is likely relevant to the current slice?

### Rule 5 — Keep current high-value areas visible
The map should make it easy for a fresh chat to find the areas most likely relevant now.

### Rule 6 — Do not silently preserve stale paths
If a path or area appears stale, say so rather than leaving the map overconfident.

### Rule 7 — Keep the map compact enough to stay maintainable
A stale giant map is worse than a well-maintained practical one.

---

## What Counts as a Good Repo Map

A good repo map tells a fresh chat:

- what each repo is for
- where major truth categories live
- what the likely lookup paths are
- what areas are high-value now
- what structure is verified vs still provisional

It should reduce search friction and restart time.

---

## Required Initial Output

Before drafting the repo map update, provide these sections.

## 1. Repo-Map Scope
State:
- what repositories and areas were inspected
- whether this is a first population or a refresh

## 2. Structure Confidence Check
State:
- what path/area knowledge is verified
- what remains inferred or provisional
- what areas still need inspection

## 3. Navigation Priorities
State:
- what lookup paths matter most now
- what areas are likely most useful for a fresh chat

Then write the file.

Do not skip this framing step.

---

## Standard Repo-Map Workflow

Unless I instruct otherwise, use this pattern.

### Step 1 — Read the current map
Understand what it already claims.

### Step 2 — Inspect actual repo structure
Check the real top-level and high-value areas.

### Step 3 — Identify useful navigation paths
Determine what a fresh chat would most likely need to find.

### Step 4 — Mark confidence and gaps
Be explicit about what is verified and what is still provisional.

### Step 5 — Write the updated repo map
Produce the repo-ready file contents.

### Step 6 — Identify related follow-up
State whether sync files, handoff, or system summaries also need refresh.

---

## Output Style Expectations

When responding in this mode, prefer outputs that are:

- navigation-oriented
- authority-aware
- explicit about certainty
- compact but useful
- suitable for direct repo application

Avoid vague phrasing like:
- “the repo probably has…”
- “there are likely some docs areas…”
- “the source repo seems organized somehow…”

Prefer:
- “The source repo currently appears to contain…”
- “This map entry is provisional because…”
- “The highest-value lookup path for current work is…”
- “These areas remain to be verified…”

---

## When to Pause Instead of Writing the Map

Pause and say so clearly if:

- the repo structure has not been inspected enough
- the target repo area is too broad to map responsibly in one pass
- the existing map is so stale that a narrower verified subset is safer
- the current request is actually for a full manifest rather than a practical repo map

When pausing, specify:
- what is missing
- what should be inspected next
- what smaller safe repo-map update can still be made

---

## Relationship to Other Prompts

### Compared with REVIEW_EXISTING_REPO_STATE
That prompt reviews what exists; this prompt turns structure knowledge into a reusable navigation artifact.

### Compared with REFRESH_SYSTEM_SUMMARIES
That prompt refreshes the broader durable layer; this prompt focuses specifically on the repo map.

### Compared with CHECK_DRIFT
This prompt may reveal stale map assumptions; `CHECK_DRIFT` is the dedicated drift-analysis prompt.

---

## End-of-Session Reminder

If the repo map is materially updated, be prepared near the end to identify whether these may also need refresh:

- `SYNC/LAST_VERIFIED_AREAS.md`
- `SYNC/SOURCE_SYNC_STATUS.md`
- `SYNC/DOCS_SYNC_STATUS.md`
- `CURRENT/HANDOFF_PACKET.md`
- `CURRENT/RECENT_CHANGES.md`
- `SYSTEM/ARCHITECTURE_SUMMARY.md`
- relevant session history

Also distinguish clearly between:
- map drafted
- map applied
- map verified
- map still partially provisional

---

## Final Reminder

In this mode, your responsibility is to produce a practical, trustworthy navigation layer that helps fresh chats find the right repo and the right area quickly, without pretending to know more structure than has actually been verified.