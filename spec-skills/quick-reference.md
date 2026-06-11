# Quick Reference — Product Spec Process

## Phase map

```
Phase        Goal                        Output                      Gating condition
─────────────────────────────────────────────────────────────────────────────────────
01 Discovery  Understand the problem      5W1H + Feasibility verdict  GO verdict to proceed
02 Understand Define system boundary      I/O Contract + Edge cases   All inputs/outputs named
03 Diagnose   Find root causes            Root causes + Sub-problems  RC confirmed before solutions
04 DoD        Define success              KPIs + DoD checklist        Every metric is measurable
05 Write Spec Synthesise → spec file      specs/<name>.md             All phases complete
```

---

## Common pitfalls

| Pitfall | Signal | Fix |
|---------|--------|-----|
| Jumping to solution in Phase 01 | "We should build X" appears in discovery | Move solution language to a separate note; complete 5W1H first |
| Skipping DIAGNOSE | Moving from Phase 02 directly to Phase 04 | Always complete 5 Whys — even a 10-minute version catches wrong assumptions |
| Vague DoD items | "Feature works correctly" "Users are happy" | Rewrite as falsifiable: "UC-01 passes with 5/5 test users achieving task in < 3 min" |
| Missing edge cases | No EC- entries in Phase 02 | Always ask: empty state, duplicate action, dependency failure, max scale |
| Assumptions hidden in prose | No explicit A-XX entries | After each phase, extract all "we assume..." statements into the assumption table |
| Out of scope without reason | "X is out of scope" with no explanation | Every exclusion must have: deferred / separate feature / dependency not ready / out of product boundary |

---

## Language guide

| Use | For | Example |
|-----|-----|---------|
| **must** | Hard requirement | "The system must respond within 2 seconds" |
| **should** | Strong recommendation | "Error messages should suggest a recovery action" |
| **may** | Optional / permitted | "The manager may export the report as CSV" |
| ⚠️ UNKNOWN | Missing information that matters | "⚠️ UNKNOWN: vendor API availability at commit level" |
| ~~strikethrough~~ | Deprecated or removed decision | |

---

## Feature slug naming

```
Feature name                    → File slug
────────────────────────────────────────────
"AI Usage Tracking"             → ai-usage-tracking
"User Onboarding v2"            → user-onboarding-v2
"SSO Integration — Google"      → sso-integration-google
"Bulk Import (CSV)"             → bulk-import-csv
```

Rules: lowercase, hyphens, no special characters, no version suffix unless differentiating from an existing spec.

---

## Phase 03 — root cause type cheat sheet

```
Signal in the problem                          Likely root cause type
────────────────────────────────────────────────────────────────────
"We don't have the data"                    → Data (not captured / not accessible)
"Nobody owns this process"                  → Org (ownership gap)
"The system doesn't support it"             → Technical (architecture gap)
"There's no standard way to do it"          → Process (missing convention)
"Teams aren't incentivised to do it"        → Org (incentive misalignment)
"The integration doesn't exist"             → Technical (integration missing)
"We don't know if the tech works at scale"  → Technical (tech maturity risk)
```

---

## DoD quality test

For each DoD item, ask:
> "Can a person who did not write this feature verify it as PASS or FAIL in under 5 minutes?"

- YES → keep it
- NO → rewrite it with a specific observable condition
