# Phase 04 — Definition of Done

**Goal:** Make success concrete and measurable before writing the spec.  
"We'll know we succeeded when..." must be answerable with a yes/no, not a feeling.  
**Output file:** `specs/working/04-dod.md`  
**Prerequisite:** Phases 01–03 outputs must be in context.

---

## Success Metrics

For each root cause and sub-problem identified in Phase 03, define at least one measurable metric.

```markdown
## SUCCESS METRICS

| Metric | Current baseline | Target | Measurement method | Review cadence |
|--------|-----------------|--------|-------------------|----------------|
| [metric name] | [current value or "no data"] | [specific target] | [how it's measured — tool / query / survey] | [daily / weekly / monthly] |
```

**Rules:**
- Every metric must have a **specific numeric target** — "improve" is not a target
- Every metric must have a **measurement method** — if you can't measure it, remove it
- Include both **leading indicators** (early signals) and **lagging indicators** (final outcomes)
- 3–7 metrics is ideal; more than 10 is unmanageable

**Metric types to consider:**

| Type | Example |
|------|---------|
| Adoption | % of developers who tagged ≥ 1 commit with AI flag in last 30 days |
| Quality | % of AI-attributed commits that pass code review on first attempt |
| Performance | P95 latency for dashboard data refresh |
| Reliability | Uptime of tracking pipeline over 30 days |
| Business | Manager confidence in AI ROI decision (survey score 1–5) |
| Efficiency | Time saved by manager to compile AI usage report |

---

## Key Performance Indicators (KPIs)

Distil to 3–5 headline KPIs that represent the core value delivered.
These are what appear in stakeholder reviews.

```markdown
## KPIs

| # | KPI | Target | Timeframe |
|---|-----|--------|-----------|
| K-01 | [name] | [value] | [by when] |
| K-02 | ... | | |
```

---

## Definition of Done

A checklist. Every item must be verifiable by a third party without asking the developer.
Write each item as a complete, falsifiable statement.

```markdown
## DEFINITION OF DONE

### Functional
- [ ] [Feature] works correctly for [primary use case] — verified by [test / demo / user session]
- [ ] [Edge case EC-01 from Phase 02] is handled correctly
- [ ] [Edge case EC-02] is handled correctly
- [ ] Error states display [specific message] when [specific condition]

### Data & Contract
- [ ] All inputs in the Input Contract are validated
- [ ] All outputs in the Output Contract are produced within SLA
- [ ] Integration with [system] is verified in staging environment

### Quality
- [ ] Unit test coverage ≥ [X]% for [component]
- [ ] [Performance metric] meets SLA under [load condition]
- [ ] No [severity] accessibility issues (WCAG [level] compliance)

### Operational
- [ ] Monitoring alert configured for [critical failure mode]
- [ ] Runbook written for [common failure scenario]
- [ ] Feature flag / rollback mechanism in place

### Stakeholder
- [ ] [Primary user] has completed [N]-session usability review with ≥ [X]% task success
- [ ] Manager sign-off on KPI targets obtained
- [ ] Legal / compliance review completed (if applicable)
```

---

## Acceptance Criteria

For each major use case, define a pass/fail test.
Format: **Given** [precondition] **When** [action] **Then** [expected result]

```markdown
## ACCEPTANCE CRITERIA

### UC-01: [Use case name]
- **Given** [initial state]
- **When** [user action or system event]
- **Then** [observable result — specific, measurable]
- **And** [additional observable result if needed]

**Fail condition:** [what constitutes a failure for this use case]
```

---

## Anti-Goals

Explicitly state what success is NOT.
This prevents scope creep and misaligned expectations.

```markdown
## ANTI-GOALS

We are NOT trying to:
- [thing that looks related but is out of scope]
- [metric we are explicitly not optimising for]
- [behaviour that would be an overreach]
```

---

## Worked example

**Feature:** AI usage tracking for developers

```markdown
## SUCCESS METRICS

| Metric | Current baseline | Target | Measurement method | Review cadence |
|--------|-----------------|--------|-------------------|----------------|
| Developer adoption rate | 0% | ≥ 70% of active devs tagged ≥ 1 commit with AI flag in last 30 days | DB query: distinct dev_ids with ai_assisted=true / 30d | Weekly |
| Data pipeline reliability | N/A | ≥ 99% of commits processed within 1 hour | Event log: % processed within SLA window | Daily alert |
| Manager report generation time | ~2 hours manual | < 5 minutes | User timer study (N=5 managers) | Monthly |
| Dashboard P95 load time | N/A | < 2 seconds | Synthetic monitoring | Weekly |
| Manager AI-ROI confidence score | Unmeasured | ≥ 3.5 / 5.0 on survey | Monthly pulse survey, N≥5 | Monthly |

---

## KPIs

| # | KPI | Target | Timeframe |
|---|-----|--------|-----------|
| K-01 | Developer adoption rate | ≥ 70% of active developers | 60 days post-launch |
| K-02 | Manager report time | < 5 minutes | From day 1 |
| K-03 | Pipeline reliability | ≥ 99% uptime | Rolling 30 days |
| K-04 | Manager AI-ROI confidence | ≥ 3.5 / 5.0 | 90 days post-launch |

---

## DEFINITION OF DONE

### Functional
- [ ] Developer can tag a commit with AI flag using git commit convention — verified by demo
- [ ] Manager can view AI usage breakdown per developer and per project in dashboard
- [ ] EC-01 (untagged commit) shows as "unknown" in dashboard, not zero
- [ ] EC-02 (multiple AI tools) records all tools, not just the first
- [ ] EC-03 (opt-out request) anonymises data at aggregate level within 24 hours

### Data & Contract
- [ ] All 7 input fields validated per Input Contract (Phase 02)
- [ ] usage_summary refreshed every 24 hours as per Output Contract
- [ ] per_developer_report loads in < 2 seconds in staging under 50 concurrent users

### Quality
- [ ] Unit test coverage ≥ 80% for aggregation pipeline
- [ ] No P0 or P1 accessibility issues on dashboard (WCAG 2.1 AA)

### Operational
- [ ] PagerDuty alert fires if pipeline processing falls below 95% for > 30 minutes
- [ ] Rollback plan documented and tested in staging

### Stakeholder
- [ ] 3 managers have completed usability review of dashboard with ≥ 80% task success
- [ ] Legal sign-off on data anonymisation approach obtained

---

## ACCEPTANCE CRITERIA

### UC-01: Developer tags commit with AI assistance
- **Given** a developer has used Copilot to write a function
- **When** they commit with message containing `[ai: copilot]`
- **Then** the event is captured in the system within 60 seconds
- **And** the developer's AI usage counter increments by 1 for that project
- **Fail condition:** Event not captured, or captured with wrong developer/project attribution

### UC-02: Manager views AI usage report
- **Given** at least 10 tagged commits exist for the current month
- **When** manager opens the AI usage dashboard and selects current month
- **Then** a table shows per-developer AI usage breakdown sorted by contribution %
- **And** the page loads in under 2 seconds
- **Fail condition:** Data is stale (> 25 hours old), page exceeds 2s load, or data is missing

---

## ANTI-GOALS

We are NOT trying to:
- Monitor developers in real time or track keystrokes
- Score developer performance based on AI usage (this is a usage signal, not a quality signal)
- Replace the need for code review
- Achieve 100% coverage of all AI interactions (only commit-level signals are in scope)
```
