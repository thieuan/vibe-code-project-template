# Phase 01 — Discovery

**Goal:** Understand the problem deeply before thinking about solutions.  
**Output file:** `specs/working/01-discovery.md`

---

## Framework: 5W1H

Work through each dimension in order. For each, extract what is explicitly stated,
then surface what is implied, then flag what is unknown.

---

### WHO — Users & Stakeholders

Answer these questions from the requirement. If not stated, mark `⚠️ UNKNOWN`.

```
- Who experiences this problem?
- What is their technical level? (non-technical / developer / power user / admin)
- In what context do they encounter it? (daily workflow / occasional task / emergency)
- How many users are affected? (scale = priority signal)
- Are there multiple user groups? If yes → who is PRIMARY, who is SECONDARY?
- What is the user doing RIGHT NOW to solve this? (current workaround)
- What is their specific pain point?
- What is the consequence of that pain point? (lost time / revenue / trust)
```

Output format:
```markdown
## WHO
**Primary user:** [role] — [context] — [technical level]
**Secondary user:** [role] — [context] (if any)
**Affected scale:** ~[N] users / [team/org/all users]
**Current workaround:** [what they do today]
**Pain point:** [specific friction]
**Consequence:** [impact of not solving]
```

---

### WHAT & WHEN — Problem Definition

```
- What exactly is the problem? (state it as a gap: "user cannot X" or "system does not Y")
- When does it occur? (trigger event)
- How frequently? (every session / weekly / only during [event])
- Is there seasonality? (end of quarter / deploy day / etc.)
- At what stage of the workflow does it appear?
```

Output format:
```markdown
## WHAT & WHEN
**Problem:** Users cannot [X] when [Y]
**Trigger:** [event that causes the problem]
**Frequency:** [how often]
**Workflow stage:** [where in the flow]
**Seasonality:** [yes/no — if yes, explain]
```

---

### WHERE — Context & Platform

```
- Platform: web / mobile (iOS/Android) / desktop / IDE plugin / CLI / API / embedded
- Environment: local dev / staging / production / all
- Geography: relevant? (data residency, language, compliance)
- Workflow step: which specific screen / command / process
```

Output format:
```markdown
## WHERE
**Platform:** [list all relevant]
**Environment:** [local / staging / prod / all]
**Geography:** [relevant? if yes: regions]
**Workflow location:** [specific step/screen/command]
```

---

### WHY — Business Justification

```
- What is the business impact if this is NOT solved?
- Cost of the problem: time lost per user per [period] / revenue at risk / churn signal
- Strategic importance: nice-to-have vs. blocker vs. competitive requirement
- What happens if we do nothing? (status quo consequence)
```

Output format:
```markdown
## WHY
**Business impact:** [what breaks or degrades without this]
**Cost of problem:** [time / money / opportunity — be specific if possible]
**If we do nothing:** [consequence in 3/6/12 months]
**Priority signal:** [blocker / high / medium / low]
```

---

### HOW — Feasibility (NOT "how to build")

This section assesses whether solving the problem is viable — NOT the solution design.

```
- Hard constraints: legal / compliance / data privacy / data availability
- Tech maturity: is the required technology proven at this scale?
- Dependencies: what must exist/be ready before this can be built?
- Biggest risk: what single thing could kill this if wrong?
```

Output format:
```markdown
## HOW (Feasibility)
**Hard constraints:** [legal / data / privacy — or "none identified"]
**Unresolved dependencies:** [list or "none"]
**Tech risk:** [proven / experimental / unknown]
**Biggest risk:** [single sentence]
```

---

## Feasibility Checklist

After completing 5W1H, produce this checklist:

```markdown
## FEASIBILITY CHECKLIST

| Item | Status | Notes |
|------|--------|-------|
| Data available | ✅ GO / ❌ NO GO / ⚠️ UNKNOWN | [explain] |
| Tech proven | ✅ GO / ❌ NO GO / ⚠️ UNKNOWN | [explain] |
| Team has skill | ✅ GO / ❌ NO GO / ⚠️ UNKNOWN | [explain] |
| Timeline feasible | ✅ GO / ❌ NO GO / ⚠️ UNKNOWN | [explain] |
| Legal / compliance clear | ✅ GO / ❌ NO GO / ⚠️ UNKNOWN | [explain] |

**Overall verdict:** GO / NO GO / NEED MORE INFO

**If NEED MORE INFO — critical questions to answer:**
1. [question]
2. [question]
```

### Verdict rules
- **GO** — all items are GO or UNKNOWN with low risk → proceed to phase 02
- **NO GO** — any item is hard NO GO → stop, report blocker to user
- **NEED MORE INFO** — any UNKNOWN is high-risk → list questions, wait for answers before proceeding

---

## Worked example

**Raw requirement:** "Manager không biết developer dùng AI tool bao nhiêu"

```markdown
## WHO
**Primary user:** Engineering Manager — reviewing team productivity metrics — non-technical to mid
**Secondary user:** Developer — affected by tracking but not primary consumer of output
**Affected scale:** ~5–20 managers per mid-size org
**Current workaround:** Manually ask developers in standup / guess from commit messages
**Pain point:** No reliable data on AI tool usage per developer or per project
**Consequence:** Cannot make informed decisions on AI tool budget or training investment

## WHAT & WHEN
**Problem:** Managers cannot quantify AI tool contribution to developer output
**Trigger:** Monthly budget review / quarterly productivity reporting
**Frequency:** Monthly (budget cycle) — spikes at quarterly review
**Workflow stage:** Post-sprint / reporting phase
**Seasonality:** Yes — peaks at end of quarter

## WHERE
**Platform:** Web dashboard (manager view) + IDE / CLI (developer side for data capture)
**Environment:** Production (live usage data)
**Geography:** Not relevant unless multi-region compliance required
**Workflow location:** Manager: reporting dashboard. Developer: during coding session

## WHY
**Business impact:** AI tool subscriptions cannot be justified without usage data
**Cost of problem:** ~$50–200/month/developer in unvalidated AI tool spend
**If we do nothing:** AI tools get cut in next budget review due to no ROI evidence
**Priority signal:** High — tied to budget decision

## HOW (Feasibility)
**Hard constraints:** Developer privacy — usage data must be aggregate, not surveillance
**Unresolved dependencies:** AI tools must expose usage API or allow local instrumentation
**Tech risk:** Experimental — most AI tools have limited API access at commit level
**Biggest risk:** AI tool vendors (Copilot, Cursor) may not expose granular usage data

## FEASIBILITY CHECKLIST

| Item | Status | Notes |
|------|--------|-------|
| Data available | ⚠️ UNKNOWN | Depends on vendor API access |
| Tech proven | ⚠️ UNKNOWN | No known solution at commit-level granularity |
| Team has skill | ✅ GO | Standard web + data pipeline skills |
| Timeline feasible | ✅ GO | MVP in 4–6 weeks if data available |
| Legal / compliance clear | ⚠️ UNKNOWN | Employee monitoring laws vary by region |

**Overall verdict:** NEED MORE INFO

**Critical questions:**
1. Which AI tools are in use? Do they have usage APIs?
2. What level of granularity is needed — per-developer or per-team aggregate?
3. What region(s) are affected — employee monitoring compliance required?
```
