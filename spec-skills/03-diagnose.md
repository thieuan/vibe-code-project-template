# Phase 03 — Diagnose

**Goal:** Find the true root causes of the problem before designing any solution.  
**Principle:** A solution designed without confirmed root causes is a guess.  
If you skip this phase, every design decision downstream is potentially wrong.  
**Output file:** `specs/working/03-diagnose.md`  
**Prerequisite:** Phases 01 and 02 outputs must be in context.

---

## Method: 5 Whys

Start from the **surface problem** stated in Phase 01.  
Ask "Why?" repeatedly until you reach a cause that:
- Is structural (not a one-off event)
- Is actionable (something can be done about it)
- Doesn't lead to another "why" that changes the solution

**Rules:**
- Each answer becomes the input to the next "why"
- Stop at 3–7 whys — stopping too early gives symptoms, going too deep gives philosophy
- If a "why" branches into two different causes, follow both branches
- Stay in the problem domain — don't jump to solutions

```markdown
## 5 WHYS ANALYSIS

**Surface problem:** [copy from Phase 01 WHAT section]

| Step | Question | Answer |
|------|----------|--------|
| Why 1 | Why does [surface problem] happen? | Because [answer 1] |
| Why 2 | Why does [answer 1] happen? | Because [answer 2] |
| Why 3 | Why does [answer 2] happen? | Because [answer 3] |
| Why 4 | Why does [answer 3] happen? | Because [answer 4] |
| Why 5 | Why has [answer 4] not been fixed? | Because [answer 5 — often reveals priority/incentive] |
```

**If branching:**
```markdown
Why 3 (Branch A): ...
Why 3 (Branch B): ...
```

---

## Root Causes

Extract the distinct root causes from the 5 Whys. Each root cause should be:
- A structural gap (missing system, process, data, incentive)
- Clearly separate from the others (no duplicates)
- Addressable by a concrete solution

```markdown
## ROOT CAUSES

| ID | Root Cause | Type | Severity |
|----|-----------|------|----------|
| RC-01 | [structural gap] | technical / process / data / org | high / med / low |
| RC-02 | ... | | |
```

**Root cause types:**
- **Technical** — missing component, architecture gap, integration missing
- **Process** — no defined workflow, no enforced convention
- **Data** — data not captured, not accessible, or wrong format
- **Org** — incentive misalignment, ownership gap, skill gap

---

## Sub-Problem Decomposition

Break down the root causes into concrete, independently solvable sub-problems.
These become the "real problems to solve" — each maps to one or more features/tasks.

```markdown
## SUB-PROBLEMS

| ID | Sub-Problem | Root Cause(s) | Priority | Effort | Dependency |
|----|------------|---------------|----------|--------|------------|
| SP-01 | [concrete problem to solve] | RC-01 | P0 / P1 / P2 | S / M / L | [SP-XX or none] |
| SP-02 | ... | | | | |
```

**Priority rules:**
- **P0** — blocks core use case; must be solved in MVP
- **P1** — significantly degrades value without it; target for v1.1
- **P2** — enhancement; nice to have

**Effort rules:**
- **S** — ≤ 1 week for one developer
- **M** — 1–3 weeks for one developer
- **L** — > 3 weeks or requires multiple developers

---

## Assumption Mapping

Every diagnosis makes assumptions. List them explicitly.
An undiscovered wrong assumption = a wasted sprint.

```markdown
## ASSUMPTIONS

| ID | Assumption | Made in | Confidence | Risk if wrong | How to validate |
|----|-----------|---------|------------|---------------|----------------|
| A-01 | [what we're assuming to be true] | [phase or reasoning step] | high / med / low | [what breaks] | [experiment / user interview / data check] |
```

**Common assumption categories:**
- User behaviour assumptions ("users will tag their commits")
- Technical assumptions ("vendor API provides X data")
- Volume assumptions ("~500 events per developer per month")
- Business assumptions ("managers check this weekly")

---

## Unknowns Register

Things we do not know that could change the diagnosis.

```markdown
## UNKNOWNS

| ID | Unknown | Impact if wrong | Owner | Resolution date |
|----|---------|----------------|-------|----------------|
| U-01 | [what we don't know] | [how it changes the solution] | [who finds out] | [by when] |
```

---

## Worked example

**Feature:** AI usage tracking for developers

```markdown
## 5 WHYS ANALYSIS

**Surface problem:** Manager does not know how much AI contributes to developer output

| Step | Question | Answer |
|------|----------|--------|
| Why 1 | Why doesn't the manager know? | Because there is no data on AI usage |
| Why 2 | Why is there no data? | Because developers don't track when they use AI |
| Why 3 | Why don't developers track it? | Because there is no automatic tracking mechanism |
| Why 4 | Why is there no automatic mechanism? | Because AI tools don't expose usage APIs at commit level |
| Why 5 | Why hasn't this been solved before? | Because the need wasn't urgent until AI tool budget became a review item |

---

## ROOT CAUSES

| ID | Root Cause | Type | Severity |
|----|-----------|------|----------|
| RC-01 | No integration between AI tools and git workflow | Technical | High |
| RC-02 | No convention/process for developers to signal AI usage in commits | Process | High |
| RC-03 | No aggregation layer to consolidate usage signals into manager-readable data | Technical | High |
| RC-04 | AI tool vendors provide insufficient telemetry at the granularity needed | Data | Medium |

---

## SUB-PROBLEMS

| ID | Sub-Problem | Root Cause(s) | Priority | Effort | Dependency |
|----|------------|---------------|----------|--------|------------|
| SP-01 | Define and enforce a commit tagging convention for AI usage | RC-02 | P0 | S | none |
| SP-02 | Build a git hook / CI step to capture AI tags from commits | RC-01 | P0 | M | SP-01 |
| SP-03 | Build aggregation pipeline: events → per-developer + per-project metrics | RC-03 | P0 | M | SP-02 |
| SP-04 | Build manager dashboard showing AI contribution metrics | RC-03 | P0 | M | SP-03 |
| SP-05 | Investigate vendor API access for supplementary telemetry | RC-04 | P1 | S | none |
| SP-06 | Onboarding flow to get developer buy-in for tagging convention | RC-02 | P1 | S | SP-01 |

---

## ASSUMPTIONS

| ID | Assumption | Confidence | Risk if wrong | How to validate |
|----|-----------|------------|---------------|----------------|
| A-01 | Developers will adopt commit tagging with light friction | Medium | Low adoption → no data → no value | Pilot with 1 team for 2 weeks |
| A-02 | Git commit is the right granularity for AI tracking | Medium | May miss AI usage not tied to commits (chat, exploration) | User interviews with 5 developers |
| A-03 | Managers want per-developer breakdown, not just team aggregate | Low | Privacy concerns may require aggregate-only | Interview 3 managers before building |

---

## UNKNOWNS

| ID | Unknown | Impact if wrong | Owner | Resolution date |
|----|---------|----------------|-------|----------------|
| U-01 | Do GitHub Copilot / Cursor expose per-commit or per-session usage APIs? | Changes entire data capture approach | Tech lead | Before sprint 1 |
| U-02 | Are there employee monitoring regulations in target regions? | May require opt-in only, limiting data coverage | Legal | Before spec sign-off |
```
