# Domain Summary

## Purpose

This file provides a compressed summary of the project’s domain: the problem space, its important concepts, and the core distinctions that shape the system.

Its job is to help a fresh chat, collaborator, or future agent understand:

- what domain the project lives in
- what core concepts matter most
- what major entities, terms, or distinctions recur in the work
- what the system is fundamentally trying to model, support, or operate
- what domain misunderstandings would most likely cause bad planning or bad implementation decisions

This file is intentionally broader and more stable than current-session work artifacts, but more domain-specific than the general project overview.

It should be strong enough to orient domain reasoning without becoming a full domain specification.

---

## Usage Rules

1. Use this file for domain orientation, not minute implementation detail.
2. Keep it aligned with authoritative project truth.
3. Do not let this file become a shadow full requirements set or full specification library.
4. Summarize the domain model; do not duplicate every detailed source or docs artifact.
5. Update this file when the project’s domain framing changes materially.
6. This file should align with:
   - `SYSTEM/PROJECT_CONTEXT.md`
   - `SYSTEM/ARCHITECTURE_SUMMARY.md`
   - authoritative source-repo domain documents, if any
   - authoritative docs-repo conceptual explanations, if any

---

## Domain Snapshot

- **Primary domain:** [insert domain]
- **Domain state:** provisional / partially defined / defined / evolving
- **Primary system role in the domain:** [what the system does in domain terms]
- **Primary operators or stakeholders:** [who uses, governs, or depends on it]
- **Most important current domain concern:** [short summary]
- **Last materially reviewed:** YYYY-MM-DD

---

## Plain-Language Domain Description

Describe the domain in plain language.

This section should answer:
- What world is this system operating in?
- What is the system trying to help people do in that world?
- What kinds of things, decisions, or workflows matter most?

[insert concise domain description]

---

## Why the Domain Matters

Explain why careful domain understanding matters for this project.

Questions this section should answer:
- Why would shallow understanding lead to bad system design?
- What would go wrong if the domain were treated too generically?
- Why do domain concepts need to be named and preserved carefully?

[insert explanation]

---

## Core Domain Problem

State the central problem or set of problems the system exists to address.

Examples:
- making a governance process explicit and auditable
- separating canonical state from discussion and presentation
- managing a structured lifecycle for decisions, records, or transactions
- ensuring that eligibility, review, approval, publication, or certification rules are applied consistently

[insert domain problem summary]

---

## Domain Boundaries

Define what belongs inside the project’s domain and what does not.

### In domain
- 
- 
- 
- 
- 

### Out of domain
- 
- 
- 
- 
- 

This section helps prevent both overgeneralization and scope drift.

---

## Core Domain Concepts

List the most important concepts that a new chat must understand.

## Concept 1 — [Term]

- **Definition:**  
- **Why it matters:**  
- **Common confusions to avoid:**  
- **Where it tends to appear in the system:**  

---

## Concept 2 — [Term]

- **Definition:**  
- **Why it matters:**  
- **Common confusions to avoid:**  
- **Where it tends to appear in the system:**  

---

## Concept 3 — [Term]

- **Definition:**  
- **Why it matters:**  
- **Common confusions to avoid:**  
- **Where it tends to appear in the system:**  

---

## Concept 4 — [Term]

- **Definition:**  
- **Why it matters:**  
- **Common confusions to avoid:**  
- **Where it tends to appear in the system:**  

---

## Concept 5 — [Term]

- **Definition:**  
- **Why it matters:**  
- **Common confusions to avoid:**  
- **Where it tends to appear in the system:**  

---

## Domain Entities or Objects

List the main kinds of domain things the system must reason about.

These may be records, actors, processes, decisions, artifacts, or other meaningful objects.

### Primary entities / objects
- 
- 
- 
- 
- 

For each important entity, consider whether the system needs to know:
- lifecycle/state
- relationships
- eligibility rules
- permissions
- audit requirements
- publication or visibility behavior
- supersession/correction behavior

---

## Domain Actors

List the important kinds of actors in the domain.

Examples:
- public users
- members
- officers
- administrators
- reviewers
- proposers
- moderators
- certifiers
- systems/integrations

### Primary actors
- 
- 
- 
- 
- 

For each important actor, consider:
- what they can do
- what they cannot do
- what determines their eligibility or authority
- what records should exist about their actions

---

## Domain Workflows

Summarize the major workflows or process patterns in the domain.

### Workflow 1 — [Name]
- **Purpose:**  
- **Typical stages:**  
- **Important rules or constraints:**  
- **Important outputs:**  

### Workflow 2 — [Name]
- **Purpose:**  
- **Typical stages:**  
- **Important rules or constraints:**  
- **Important outputs:**  

### Workflow 3 — [Name]
- **Purpose:**  
- **Typical stages:**  
- **Important rules or constraints:**  
- **Important outputs:**  

This section helps anchor domain reasoning in behavior rather than just nouns.

---

## Key Domain Distinctions

List the distinctions that matter most and should not be blurred.

Examples:
- discussion vs canonical state
- draft vs accepted
- proposal vs enacted outcome
- actor identity vs role/eligibility
- publication vs internal processing
- correction vs overwrite
- process record vs public presentation

### Important distinctions
- 
- 
- 
- 
- 

These distinctions often become architectural boundaries later.

---

## Domain Rules and Constraints

List the kinds of rules that shape domain behavior.

Examples:
- eligibility rules
- state transition rules
- approval or threshold rules
- publication rules
- visibility rules
- supersession/correction rules
- versioned-rule application
- audit requirements

### Important rule categories
- 
- 
- 
- 
- 

If specific rules are especially stable and must not be broken, also capture them in:
- `SYSTEM/SYSTEM_INVARIANTS.md`

---

## Domain State and Lifecycle Thinking

Explain whether the domain depends on explicit lifecycles or state machines.

Questions this section should answer:
- Are important entities stateful?
- Do transitions need to be explicit and auditable?
- Are there terminal states?
- Are corrections done by overwrite or supersession?
- Does time or status materially affect permissions and outcomes?

[insert lifecycle summary]

This section is especially important if the project models formal processes rather than loose content.

---

## Auditability / Traceability Expectations

Explain what the domain expects in terms of auditability, traceability, and historical integrity.

Questions this section should answer:
- What actions need records?
- What events matter for later review?
- What should be immutable?
- How should corrections be represented?
- What should be attributable to actors, roles, rules, or timestamps?

[insert auditability summary]

---

## Visibility / Publication Expectations

Explain how the domain treats visibility, disclosure, publication, and audience separation.

Questions this section should answer:
- What is public vs internal?
- What is canonical vs presentational?
- What must be published?
- What may remain internal?
- How should public presentation relate to authoritative internal state?

[insert visibility/publication summary]

---

## Domain Risks

List major domain-level risks.

Examples:
- over-simplifying a formal process
- failing to separate discussion from canonical state
- treating visibility/presentation as the same as authority
- failing to model eligibility or permissions correctly
- failing to preserve audit trails or historical integrity

### Domain risks
- 
- 
- 
- 
- 

These are domain reasoning risks, not just implementation bugs.

---

## Domain Assumptions

List the assumptions currently shaping domain interpretation.

- 
- 
- 
- 
- 

If any of these assumptions are uncertain, label them clearly:
- verified
- inferred
- provisional
- needs source verification
- needs docs verification

---

## Domain Questions That Matter Most

List the most important domain questions a fresh chat should keep in mind.

- 
- 
- 
- 
- 

These should be domain-shaping questions, not tiny tactical ones.

More immediate unresolved questions belong in:
- `CURRENT/OPEN_QUESTIONS.md`

---

## Relationship to Architecture

Explain how the domain influences architectural design.

Questions this section should answer:
- What architectural boundaries come from domain boundaries?
- What workflows require explicit modeling?
- What records or services exist because the domain demands them?
- What must architecture preserve about the domain?

[insert explanation]

---

## Relationship to Documentation

Explain how domain understanding should affect the docs repository.

Questions this section should answer:
- What domain concepts require careful docs treatment?
- What terminology must remain consistent?
- What audience-specific explanations may be needed?
- What distinctions must docs avoid flattening or misrepresenting?

[insert explanation]

---

## Relationship to Current Work

Explain how the current active project work relates to domain understanding.

Questions this section should answer:
- Is current work clarifying the domain, documenting it, or implementing it?
- What domain misunderstanding would most likely derail current work?
- What domain distinctions should the next chat preserve?

[insert explanation]

---

## What a New Chat Must Understand Quickly

A fresh chat should leave this file understanding:

- what domain the project is operating in
- what the main domain concepts are
- what the most important distinctions are
- what the main entities/actors/workflows are
- what kinds of rules and traceability requirements matter
- what domain-level misunderstandings would be dangerous

If this file does not make those points clear, it needs revision.

---

## What This File Should Not Try to Do

This file should not:

- become a full requirements specification
- become a detailed entity schema catalog
- become a session log
- duplicate all architecture docs
- duplicate all conceptual docs in the docs repository
- replace detailed domain documents in the source repo

Its job is compressed domain orientation.

---

## Notes for the Next Chat

Use this section for durable domain-orientation notes.

Examples:
- which concept is most often misunderstood
- which distinction matters most to preserve
- which domain assumption should be verified before implementation or docs changes

- 
- 
- 
- 

---

## Update Guidance

Update this file when:

- the project’s domain framing changes materially
- new domain concepts become central
- a key distinction becomes clearer or changes
- domain scope changes materially
- authoritative domain truth changes enough that this summary becomes misleading
- the existing summary no longer helps a fresh chat reason correctly

Do not update this file for minor task churn.

---

## Maintenance Standard

This file should always be:

- domain-centered
- concise relative to full domain documentation
- clear about concepts and distinctions
- aligned with authoritative repo truth
- useful to humans and LLMs
- stable enough to orient future work across sessions

If this file becomes vague or stale, future chats will reason about the wrong problem space.