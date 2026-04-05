---
id: system-system-invariants
title: System Invariants
doc_type: system_invariants
status: draft
version: 1.0.0
repo_owner: context
authority_scope: cross-repo-invariants-and-non-negotiable-rules
canonical: true
generated: false
llm_authored: true
human_approval_required: true
change_control: approval-gated
supersedes: null
superseded_by: null
last_reviewed: 2026-04-05
related_files:
  - SYSTEM/PROJECT_CONTEXT.md
  - SYSTEM/ARCHITECTURE_SUMMARY.md
  - SYSTEM/WORKFLOW_MANIFEST.md
  - SYSTEM/AUTOMATION_BLUEPRINT.md
---

# System Invariants

## Purpose

This file defines the project’s most important stable rules and must-not-break truths.

Its job is to capture the constraints and principles that should remain true even as:

- sessions change
- priorities change
- active work changes
- documentation evolves
- implementation expands
- the continuity system matures

A fresh chat should be able to read this file and quickly understand the boundaries it must not casually violate.

This file is for durable invariants, not temporary preferences or short-lived tactics.

---

## Usage Rules

1. Record only rules that are intended to remain stable across sessions and work slices.
2. Keep this file focused on durable constraints and must-not-break principles.
3. Do not put volatile task details here.
4. If an invariant changes, that is a meaningful event and should usually also be reflected in:
   - `SYSTEM/PROJECT_CONTEXT.md`
   - `SYSTEM/ARCHITECTURE_SUMMARY.md`
   - `CURRENT/RECENT_CHANGES.md`
   - `CURRENT/HANDOFF_PACKET.md`
5. If an invariant is violated or at risk, note that in:
   - `SYNC/DRIFT_LOG.md`
   - `CURRENT/BLOCKERS.md`
   - `CURRENT/HANDOFF_PACKET.md`
   as appropriate.
6. This file should align with the actual authoritative repo state.

---

## Invariant Snapshot

- **Date last updated:** YYYY-MM-DD
- **Invariant set status:** draft / active / under review
- **Number of active invariants:** [number]
- **Primary scope:** source / docs / context / cross-repo / workflow
- **Last materially reviewed:** YYYY-MM-DD

---

## How to Read This File

Use this file to answer:

- what rules must remain true
- what boundaries should not be casually crossed
- what a new chat must preserve even while changing other things
- what assumptions are foundational rather than temporary

This file is not a style guide, not a task list, and not a full architecture spec.

It is the durable constraint layer for the project and its operating model.

---

## Core Invariants

## Invariant 1 — Source Repository Owns Implementation Truth

- **Category:** authority / architecture / workflow
- **Status:** active
- **Scope:** source repo / cross-repo

### Statement
The source repository is the canonical authority for implementation truth.

### Meaning
Implementation truth includes, but is not limited to:
- source code
- tests
- contracts/specifications
- migrations
- accepted engineering architecture decisions
- implementation-facing technical reality

### Practical implications
- summaries elsewhere do not override source truth
- docs should not invent implementation truth independent of source verification
- context summaries must defer to source truth when discrepancies exist

### Violation indicators
- context summary contradicts source implementation
- docs describe implementation behavior not verified against source
- new work assumes implementation truth from chat memory alone

---

## Invariant 2 — Docs Repository Owns Published Documentation Presentation

- **Category:** authority / docs / workflow
- **Status:** active
- **Scope:** docs repo / cross-repo

### Statement
The docs repository is the canonical authority for the published documentation layer.

### Meaning
The docs repository owns:
- documentation site structure
- published docs navigation
- tutorials
- how-to guides
- conceptual explanations
- reference pages
- documentation presentation and audience organization

### Practical implications
- published docs should be maintained in the docs repo
- context notes should not become the de facto docs site
- implementation-facing truth still requires source verification

### Violation indicators
- documentation truth lives only in context notes
- docs structure decisions are tracked only in chat
- a published explanation diverges from the maintained docs repo without being treated as drift

---

## Invariant 3 — Context Repository Owns AI Continuity and Handoff

- **Category:** continuity / workflow / operating model
- **Status:** active
- **Scope:** context repo / cross-repo

### Statement
The context repository is the canonical continuity and handoff layer for ChatGPT-assisted project work.

### Meaning
The context repository exists to preserve:
- active state
- handoff state
- recent meaningful changes
- current priorities
- current active slice
- system summaries
- sync/drift awareness
- restart prompts and templates

### Practical implications
- a new chat should begin here for orientation
- session-end state capture should update this repo
- this repo should remain high-signal and continuity-oriented

### Violation indicators
- important continuity state remains only in chat
- handoff artifacts are skipped repeatedly
- new chats must reconstruct state mainly from memory or guesswork

---

## Invariant 4 — Chat Sessions Are Temporary Reasoning Space, Not Durable Truth

- **Category:** continuity / epistemic / workflow
- **Status:** active
- **Scope:** workflow / cross-repo

### Statement
Chat sessions are temporary reasoning workspaces and must not be treated as the durable home of important project state.

### Meaning
Chats are useful for:
- reasoning
- decomposition
- exploration
- drafting
- synthesis
- iteration

Chats are not sufficient as the long-term home for:
- accepted decisions
- current phase/priority state
- active slice state
- authoritative implementation truth
- authoritative docs truth

### Practical implications
- meaningful work should be persisted into the correct repo
- restart quality should depend on repositories, not fragile conversational memory
- a chat can end without destroying continuity

### Violation indicators
- “the truth” exists only in an old conversation
- new chats cannot continue without large custom re-explanations
- accepted decisions remain unpromoted after sessions end

---

## Invariant 5 — Authority Order Must Remain Explicit

- **Category:** authority / cross-repo
- **Status:** active
- **Scope:** all repos

### Statement
When repositories conflict, the authority order is:

1. source repository
2. docs repository
3. context repository

### Meaning
This order governs how conflicts are interpreted and resolved.

### Practical implications
- context summaries never outrank source truth
- docs presentation truth does not override source implementation truth
- drift resolution must identify the authoritative repo first

### Violation indicators
- context repo is treated as equal implementation authority
- docs wording is treated as implementation proof without source verification
- conflicts are resolved informally without reference to authority order

---

## Invariant 6 — Accepted Decisions Must Be Promoted

- **Category:** workflow / governance / continuity
- **Status:** active
- **Scope:** cross-repo

### Statement
A decision discussed in chat is not authoritative until it is promoted into the appropriate repository.

### Meaning
Promotion rules:
- source repo for implementation truth
- docs repo for published documentation truth
- context repo for continuity state and working-memory packaging

### Practical implications
- “accepted” must not be confused with “mentioned”
- repo-ready outputs should be applied where they belong
- the context repo may summarize accepted truth but should not silently originate it in place of the correct repo

### Violation indicators
- important decisions live only in chat
- source/docs truth changes are reflected only in context notes
- session handoff implies a decision is settled when it was never promoted

---

## Invariant 7 — Every Meaningful Session Ends With State Capture

- **Category:** continuity / operating discipline
- **Status:** active
- **Scope:** context repo / workflow

### Statement
Any meaningful session should end with explicit continuity capture.

### Meaning
At minimum, session-end review should consider updating:
- `CURRENT/HANDOFF_PACKET.md`
- `CURRENT/RECENT_CHANGES.md`

And when relevant:
- `CURRENT/CURRENT_PRIORITIES.md`
- `CURRENT/ACTIVE_WORK.md`
- `CURRENT/BLOCKERS.md`
- `CURRENT/OPEN_QUESTIONS.md`
- historical session records

### Practical implications
- restart quality remains high
- active state does not silently drift
- new chats can continue with less rediscovery

### Violation indicators
- handoff packet is stale after substantial work
- recent changes do not reflect recent sessions
- current priorities and active work no longer match actual execution

---

## Invariant 8 — Active State and Durable Context Must Stay Distinct

- **Category:** information architecture / continuity
- **Status:** active
- **Scope:** context repo

### Statement
Fast-changing operational state and slower-changing durable summaries must remain distinct.

### Meaning
- `CURRENT/*` files are for active operational state
- `SYSTEM/*` files are for durable orientation and summaries

### Practical implications
- current-state files stay executable and current
- system-summary files stay stable and high-signal
- new chats can read in layers instead of wading through mixed-purpose artifacts

### Violation indicators
- current files become giant historical essays
- system files become session logs
- active slice and durable context are mixed so heavily that restart clarity drops

---

## Invariant 9 — Drift Must Be Surfaced, Not Hidden

- **Category:** sync / verification / cross-repo quality
- **Status:** active
- **Scope:** all repos

### Statement
Cross-repo drift is expected sometimes, but it must be explicitly surfaced and corrected.

### Meaning
When drift is found:
1. identify the authoritative source
2. record the drift
3. correct stale artifacts
4. update continuity artifacts if needed

### Practical implications
- mismatches do not silently accumulate
- fresh chats are less likely to build on stale assumptions
- authority boundaries remain operational, not theoretical

### Violation indicators
- stale summaries are left unmarked
- docs/source conflicts are ignored
- context files continue to reflect outdated assumptions after source changes

---

## Invariant 10 — Verification Precedes Confident Claims About Reality

- **Category:** epistemic / workflow / correctness
- **Status:** active
- **Scope:** source / docs / context / chat

### Statement
Implementation-facing or documentation-facing claims should be verified against authoritative repo state before being treated as settled reality.

### Meaning
This especially applies to:
- implementation details
- architecture boundaries
- docs coverage claims
- file/path assumptions
- repo role assumptions
- sync status claims

### Practical implications
- new chats should reconstruct and verify before acting
- summaries should distinguish verified from inferred
- proposed work should not pretend to be confirmed state

### Violation indicators
- confident statements based only on remembered chat content
- stale repo assumptions treated as current truth
- unverified summaries driving downstream work

---

## Invariant 11 — The Context Repository Must Remain High-Signal

- **Category:** continuity / repository hygiene
- **Status:** active
- **Scope:** context repo

### Statement
The context repository must remain compressed, operational, and high-signal.

### Meaning
It should prioritize:
- orientation
- handoff
- active state
- restart quality
- concise summaries
- sync awareness

It should avoid becoming:
- a giant duplicate docs set
- a shadow source repo
- an uncurated note dump
- a storage place for every conversational byproduct

### Practical implications
- only meaningful continuity artifacts belong here
- current files should be concise and operational
- durable summaries should stay intentionally maintained

### Violation indicators
- context repo bloats without improving restart quality
- critical files become too long to scan
- continuity artifacts are buried under low-value material

---

## Invariant 12 — Exact Next-Step Clarity Must Be Preserved

- **Category:** execution / continuity
- **Status:** active
- **Scope:** context repo / workflow

### Statement
The next chat must be able to identify the next concrete action without major ambiguity.

### Meaning
Handoff artifacts should make clear:
- what to do next
- which repo is involved
- which files/areas matter
- what must be verified first
- what is blocked or deferred

### Practical implications
- execution can resume quickly
- new chats avoid wandering or redoing orientation work
- priorities, active work, and next actions remain aligned

### Violation indicators
- handoff ends with vague language like “continue”
- active work is too broad to execute
- next actions are missing or detached from priorities

---

## Invariant 13 — Distinguish Discussed, Drafted, Applied, Committed, and Verified

- **Category:** trust / continuity / workflow
- **Status:** active
- **Scope:** all repos / workflow

### Statement
The project must keep clear distinctions between work states.

### Meaning
At minimum, distinguish:
- discussed
- drafted
- applied
- committed
- pushed
- verified

### Practical implications
- restart summaries remain trustworthy
- future chats understand what is real vs merely prepared
- no false confidence about repo state

### Violation indicators
- drafted content is described as already applied
- uncommitted changes are treated as durable
- repo state is described as verified when it has not been checked

---

## Candidate Invariants Under Review

Use this section for possible future invariants that are not yet accepted.

### Candidate 1
- **Statement:**  
- **Why it may deserve invariant status:**  
- **Current status:** proposed / under review

### Candidate 2
- **Statement:**  
- **Why it may deserve invariant status:**  
- **Current status:** proposed / under review

Do not move items into the core invariant set until they are actually accepted.

---

## Invariant Violation Handling

When an invariant is violated or plausibly at risk:

1. identify the violated invariant
2. identify the affected repositories/files
3. determine whether work must pause
4. log drift or blockers as appropriate
5. correct the authoritative state first
6. refresh continuity artifacts afterward
7. note the correction in recent changes if it materially affects restart quality

Use:
- `SYNC/DRIFT_LOG.md`
- `CURRENT/BLOCKERS.md`
- `CURRENT/HANDOFF_PACKET.md`
- `CURRENT/RECENT_CHANGES.md`

as appropriate.

---

## Relationship to Other Files

Use this file together with:

- `SYSTEM/PROJECT_CONTEXT.md` for durable project orientation
- `SYSTEM/ARCHITECTURE_SUMMARY.md` for structural summary
- `SYSTEM/REPO_MAP.md` for navigation and repo contents
- `CURRENT/HANDOFF_PACKET.md` for immediate session continuity
- `SYNC/DRIFT_LOG.md` for known invariant-threatening mismatches

This file should be more stable than most other context artifacts.

---

## What This File Should Not Try to Do

This file should not:

- track temporary tactics
- store current priorities
- store the active slice
- replace detailed source-repo architecture docs
- record every preference that might change next session
- become a long narrative of “why” for every tiny decision

Its purpose is durable constraint clarity.

---

## Notes for the Next Chat

Use this section for durable guidance about invariants.

Examples:
- which invariant is easiest to violate accidentally
- which invariant matters most to restart quality
- which invariant should be checked before cross-repo edits

- 
- 
- 
- 

---

## Update Guidance

Update this file when:

- a stable rule becomes explicit enough to deserve invariant status
- an invariant is retired or materially revised
- the repo operating model changes in a way that changes must-not-break rules
- repeated failure modes reveal a missing invariant
- the current invariant set no longer reflects actual operating discipline

Do not update this file for minor day-to-day task changes.

---

## Maintenance Standard

This file should always be:

- durable
- explicit
- non-volatile
- cross-repo aware
- aligned with actual operating discipline
- useful to humans and LLMs
- strong enough to prevent casual boundary violations

If this file becomes weak, stale, or overloaded, the project will gradually lose its structural discipline.