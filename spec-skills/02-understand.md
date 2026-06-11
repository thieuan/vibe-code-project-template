# Phase 02 — Understand

**Goal:** Define the exact boundary of the system/feature. Establish what goes in, what comes out,
and what this feature does NOT touch. No solution design yet — only contracts and boundaries.  
**Output file:** `specs/working/02-understand.md`  
**Prerequisite:** Phase 01 discovery output must be in context.

---

## System Boundary

Define the hard edge between "inside this feature" and "outside this feature".

```markdown
## SYSTEM BOUNDARY

**Inside scope:**
- [capability 1]
- [capability 2]

**Outside scope (explicitly):**
- [thing that looks related but is not included]
- [adjacent feature deferred to later]

**Replaces / modifies:**
- [existing component this touches or replaces — or "none"]

**Does NOT replace:**
- [existing system this coexists with]
```

---

## Input Contract

For every input this feature/system receives:

```markdown
## INPUT CONTRACT

| Input | Type | Source | Required | Validation rules |
|-------|------|--------|----------|-----------------|
| [name] | string / int / file / event / … | [UI / API / webhook / DB / user] | yes / no | [min/max, format, allowed values] |
```

**Rules for filling this table:**
- List every input, including implicit ones (e.g. authenticated user session, timestamps)
- `Source` = where the data physically comes from
- `Validation rules` = what makes an input invalid — be specific, not "must be valid"
- If input source is a third-party API, note it — it becomes an integration point

---

## Output Contract

For every output this feature/system produces:

```markdown
## OUTPUT CONTRACT

| Output | Type | Destination | Format | SLA / freshness |
|--------|------|-------------|--------|-----------------|
| [name] | [type] | [where it goes: UI / API response / DB / webhook / file] | [JSON / markdown / CSV / …] | [real-time / < 500ms / daily batch / …] |
```

**Rules:**
- List outputs including side effects (e.g. "audit log entry created", "email sent")
- SLA = the performance expectation the user/system has for this output
- If output feeds another system, note the downstream consumer

---

## Integration Points

List every external system, API, service, or database this feature touches.

```markdown
## INTEGRATION POINTS

| System | Direction | Protocol | Auth | Availability SLA | Owner |
|--------|-----------|----------|------|-----------------|-------|
| [system name] | reads from / writes to / both | REST / gRPC / DB query / event | API key / OAuth / IAM | [uptime] | [team/vendor] |
```

**Flag these explicitly:**
- Third-party services that could be unavailable
- Systems owned by other teams (dependency risk)
- Legacy systems with undocumented behaviour

---

## State Model (if applicable)

If the feature involves entities that change state over time:

```markdown
## STATE MODEL

Entity: [name]

States: [draft] → [submitted] → [approved] → [rejected] → [archived]

Transitions:
- [draft] → [submitted]: triggered by [user action / event]
- [submitted] → [approved]: triggered by [condition]
- [submitted] → [rejected]: triggered by [condition]

Terminal states: [approved, rejected, archived]
```

Only include if there are 3+ meaningful states. Skip if stateless.

---

## Edge Cases to Decide

List ambiguous cases that require a product decision.
These are NOT bugs or errors — they are undefined behaviour that must be specified.

```markdown
## EDGE CASES (requires decision)

| # | Scenario | Options | Recommended | Decision needed by |
|---|----------|---------|-------------|-------------------|
| EC-01 | [what happens when X] | A: [option] / B: [option] | [A or B + reason] | [owner] |
```

**How to identify edge cases:**
- What happens when required input is missing?
- What happens when the same action is performed twice?
- What happens when a dependency is unavailable?
- What happens at scale limits (e.g. 0 items, 1 item, 10,000 items)?
- What happens when permissions are insufficient?

---

## Assumptions Made in This Phase

```markdown
## PHASE 02 ASSUMPTIONS

- A1: [assumption] — [why it was made] — [risk if wrong]
- A2: ...
```

---

## Worked example

**Feature:** AI usage tracking for developers

```markdown
## SYSTEM BOUNDARY

**Inside scope:**
- Capturing AI tool usage events at commit/session level
- Aggregating usage per developer and per project
- Displaying summary dashboard for managers

**Outside scope:**
- Real-time monitoring of developer screens
- Enforcing which AI tools can be used
- Code quality scoring (separate feature)

**Replaces / modifies:** None — net new feature
**Does NOT replace:** Existing git analytics dashboard

---

## INPUT CONTRACT

| Input | Type | Source | Required | Validation rules |
|-------|------|--------|----------|-----------------|
| git_commit_id | string (SHA) | git hook / CI pipeline | yes | 40-char hex |
| ai_tool_name | string | developer tag / env detection | yes | enum: [copilot, cursor, codewhisperer, other] |
| ai_assisted | boolean | developer tag in commit msg | yes | true/false |
| lines_changed | int | git diff | yes | ≥ 0 |
| timestamp | ISO 8601 | git metadata | yes | must be ≤ now |
| developer_id | string | git author email (hashed) | yes | valid email format before hash |
| project_id | string | repo name + org | yes | non-empty |

---

## OUTPUT CONTRACT

| Output | Type | Destination | Format | SLA |
|--------|------|-------------|--------|-----|
| usage_summary | aggregate metrics | Manager dashboard API | JSON | refresh every 24h |
| per_developer_report | table | Manager dashboard UI | rendered table | on-demand, < 2s |
| raw_events | event log | internal DB | JSON lines | write < 500ms per event |
| audit_trail | log | compliance storage | append-only JSON | write < 1s |

---

## INTEGRATION POINTS

| System | Direction | Protocol | Auth | Availability SLA | Owner |
|--------|-----------|----------|------|-----------------|-------|
| GitHub / GitLab | reads from | Webhook / REST API | OAuth token | 99.9% | vendor |
| AI vendor APIs | reads from (optional) | REST | API key | varies | vendor |
| Internal user DB | reads from | DB query | service account | 99.9% | platform team |
| Manager dashboard | writes to | REST API | JWT | 99.5% | this team |

---

## EDGE CASES (requires decision)

| # | Scenario | Options | Recommended | Decision needed by |
|---|----------|---------|-------------|-------------------|
| EC-01 | Developer forgets to tag commit | A: count as 0% AI / B: mark unknown | B — unknown is honest | PM before sprint 1 |
| EC-02 | Multiple AI tools used in one session | A: first wins / B: all recorded | B — record all | PM before sprint 1 |
| EC-03 | Developer opts out / privacy request | A: exclude entirely / B: anonymise | B — keep aggregate integrity | Legal + PM |
```
