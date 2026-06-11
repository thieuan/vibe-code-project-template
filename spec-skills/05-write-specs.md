# Phase 05 — Write Specs

**Goal:** Synthesise all previous phase outputs into a single, complete Product Specification file.  
This document is the source of truth for design, engineering, and QA.  
**Output file:** `specs/<feature-slug>.md`  
**Prerequisite:** Phases 01–04 outputs must be in context.

---

## File naming

Use kebab-case derived from the feature name:
- "AI usage tracking" → `specs/ai-usage-tracking.md`
- "User onboarding flow" → `specs/user-onboarding-flow.md`

---

## Spec template

Use this exact structure. Every section is required.
Mark sections `N/A — [reason]` if genuinely not applicable, never omit them.

---

```markdown
# [Feature Name] — Product Specification

> **Status:** Draft / In Review / Approved / Deprecated  
> **Version:** 1.0  
> **Last updated:** [YYYY-MM-DD]  
> **Authors:** [names or roles]  
> **Reviewers:** [names or roles]

---

## One-Liner

[Feature] helps [Primary User] [achieve what outcome] by [high-level approach — no implementation detail].

_Example: "AI Usage Dashboard helps Engineering Managers quantify AI tool ROI by automatically
capturing commit-level AI signals and aggregating them into a per-developer usage report."_

---

## Problem Statement

[2–3 paragraphs synthesised from Phase 01. Cover: who is affected, what problem they have,
why it matters now, and what happens if it is not solved. No solution language here.]

---

## Target Users

| Role | Description | Usage context | Priority |
|------|-------------|---------------|----------|
| [Primary user] | [who they are] | [when/how they use this] | Primary |
| [Secondary user] | [who they are] | [when/how they use this] | Secondary |

**Out of scope users:** [who will NOT use this feature and why]

---

## Use Cases

For each use case, follow this format exactly:

### UC-01: [Name — verb + object, e.g. "Tag commit with AI flag"]

| Field | Detail |
|-------|--------|
| **Actor** | [who performs this] |
| **Description** | [1–2 sentences: what the user wants to accomplish] |
| **Preconditions** | [what must be true before this use case begins] |
| **Trigger** | [what event initiates this use case] |

**Steps:**
1. [User action]
2. [System response]
3. [User action]
4. [System response]

**Postconditions (success):** [what is true after successful completion]  
**Postconditions (failure):** [what is true after a failure]

---

[Repeat UC-02, UC-03, etc.]

---

## User Flows

### Happy path: [Use case name]

```
[Entry point]
    │
    ▼
[Step 1: user action] ──► [System response]
    │
    ▼
[Step 2: user action] ──► [System response]
    │
    ▼
[Result / terminal state]
```

### Alternatives

| Condition | Flow | Outcome |
|-----------|------|---------|
| If [X condition] | → [alternative path] | [result] |
| If [Y condition] | → [alternative path] | [result] |

### Error states

| Error condition | User-facing message | Recovery action |
|----------------|--------------------|--------------| 
| [What goes wrong] | "[Exact message text]" | [What user can do] |

---

## Data Contract

### Inputs

| Field | Type | Source | Required | Validation |
|-------|------|--------|----------|------------|
| [from Phase 02] | | | | |

### Outputs

| Output | Type | Destination | Format | SLA |
|--------|------|-------------|--------|-----|
| [from Phase 02] | | | | |

### Integration points

[Summary table from Phase 02 — systems this feature reads from or writes to]

---

## Metrics & KPIs

[KPI table from Phase 04]

| # | KPI | Baseline | Target | Timeframe |
|---|-----|----------|--------|-----------|

---

## Definition of Done

[Checklist from Phase 04 — copy verbatim]

---

## Out of Scope

The following are explicitly excluded from this version:

- [item] — [reason / deferred to when]
- [item] — [reason]

---

## Assumptions & Risks

| # | Type | Statement | Confidence | Impact if wrong | Mitigation |
|---|------|-----------|------------|----------------|------------|
| A-01 | Assumption | [from Phase 03] | High/Med/Low | [consequence] | [action] |
| R-01 | Risk | [from Phase 03 unknowns] | High/Med/Low | [consequence] | [action] |

---

## Draft Roadmap

| Milestone | Deliverable | Target date | Owner | Status |
|-----------|-------------|-------------|-------|--------|
| MVP | [SP-01 + SP-02 from Phase 03] | [date] | [team] | Not started |
| v1.1 | [SP-05 + SP-06] | [date] | [team] | Not started |

---

## Open Questions

| # | Question | Owner | Due date | Status |
|---|----------|-------|----------|--------|
| Q-01 | [from edge cases / unknowns] | [who answers it] | [by when] | Open |

---

## Changelog

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | [date] | [author] | Initial draft |
```

---

## Writing rules

### Language
- Use active voice: "The system sends an email" not "An email is sent"
- Use present tense for behaviour: "The dashboard shows..." not "The dashboard will show..."
- Use specific numbers: "within 2 seconds" not "quickly"
- Use "must" for requirements, "should" for recommendations, "may" for options

### One-Liner formula
```
[Feature name] helps [Primary User persona]
[achieve measurable outcome]
by [high-level mechanism — no code, no implementation].
```

Bad: "A dashboard that shows AI data using React and PostgreSQL"  
Good: "AI Usage Dashboard helps Engineering Managers make AI tool budget decisions by surfacing per-developer AI contribution metrics automatically from git history"

### Use Cases
- Name as **verb + object**: "Tag commit", "View usage report", "Export monthly data"
- Each step alternates: User action → System response → User action → System response
- Steps should be at workflow level, not UI level ("User submits form" not "User clicks the blue button")

### User Flows
- Happy path first, then alternatives, then errors
- Alternatives = valid paths that are not the primary path
- Errors = invalid states, failures, permission denials

### Out of Scope
- Every item must explain WHY it's out of scope
- Acceptable reasons: "deferred to v2", "separate feature", "outside product boundary", "requires dependency not ready"
- Never just list items without reason — ambiguous exclusions cause re-work

### Roadmap
- Milestones map to sub-problems from Phase 03
- MVP = P0 sub-problems only
- Dates are targets, not commitments — mark as estimates if unconfirmed
- Owner = team or role, not individual name (reduces churn when people change)

---

## Quality checklist before saving

Before writing the final file, verify:

- [ ] One-Liner follows the formula and contains no implementation details
- [ ] Every use case has all required fields
- [ ] Every input in the Data Contract has validation rules
- [ ] Every metric has a measurement method and numeric target
- [ ] Every DoD item is falsifiable (yes/no verifiable by a third party)
- [ ] Out of Scope items all have a reason
- [ ] Every assumption from Phase 03 appears in Assumptions & Risks
- [ ] Every unknown from Phase 03 appears in Open Questions
- [ ] No solution design appears in Problem Statement section
- [ ] File is saved to `specs/<feature-slug>.md`
