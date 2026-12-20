---
name: product-spec
description: >
  Run a full Product Specification process from a raw requirement through 5 structured steps:
  Discovery (5W1H + feasibility), Understand (I/O contract), Diagnose (root cause + 5 Whys),
  Definition of Done (metrics + KPIs), and Write Specs (complete markdown spec file).
  Use this skill whenever a user provides a raw requirement, feature request, problem statement,
  or asks to "write a spec", "define requirements", "analyse this problem", "create a PRD",
  "make a product spec", or "help me think through this feature". Also trigger when the user
  shares a vague idea and needs it structured before any code is written.
---

# Product Spec — Orchestrator

Turn a raw requirement into a complete, structured Product Specification through 5 phases.

## When to use this skill

- User provides any raw requirement, feature idea, or problem description
- User says: "write a spec", "create a PRD", "define requirements", "analyse this problem"
- User shares a vague idea before implementation begins
- User wants to validate feasibility before building

## Workflow Overview

```
Raw Requirement
      │
      ▼
[01 DISCOVERY]  ──► 5W1H analysis + Feasibility checklist → GO / NO GO / NEED INFO
      │
      ▼
[02 UNDERSTAND] ──► System boundary + I/O Contract + Integration points
      │
      ▼
[03 DIAGNOSE]   ──► 5 Whys → Root Causes → Sub-problems → Assumption mapping
      │
      ▼
[04 DOD]        ──► Metrics + KPIs + Acceptance criteria + Definition of Done
      │
      ▼
[05 WRITE SPECS]──► Complete spec.md file saved to repo
```

## How to run

### Full run (default)
When the user provides a raw requirement with no other instruction, run all 5 phases sequentially.
After each phase, **briefly summarise the output** (3–5 bullets) before continuing.
Ask for confirmation only if a phase produces a **NO GO** or critical unknowns.

### Partial run
If the user specifies a phase (e.g. "just do discovery" or "skip to write specs"), jump directly.
Always include prior-phase context if available.

### Interactive mode
If the user asks to "do this interactively" or "ask me questions", switch to Q&A mode:
present key questions from each phase and wait for answers before proceeding.

## Phase reference

Read the relevant reference file before executing each phase:

| Phase | Reference file | Key output |
|-------|---------------|------------|
| 01 Discovery | `references/01-discovery.md` | 5W1H analysis + Feasibility checklist |
| 02 Understand | `references/02-understand.md` | System boundary + I/O contract |
| 03 Diagnose | `references/03-diagnose.md` | Root causes + Sub-problem list |
| 04 DoD | `references/04-dod.md` | Metrics + KPI table + DoD checklist |
| 05 Write Specs | `references/05-write-specs.md` | `specs/<feature-name>.md` file |

## Output files

All outputs are saved as markdown files:

```
specs/
├── <feature-name>.md          ← final spec (from phase 05)
└── working/
    ├── 01-discovery.md        ← phase 01 output
    ├── 02-understand.md       ← phase 02 output
    ├── 03-diagnose.md         ← phase 03 output
    └── 04-dod.md              ← phase 04 output
```

If a `specs/` directory does not exist, create it at the project root.
If no project root is detectable, create in the current working directory.

## Critical rules

1. **Never skip DIAGNOSE** — no solution design before root causes are confirmed
2. **Carry context forward** — each phase receives all previous phase outputs as context
3. **Flag unknowns explicitly** — use `⚠️ UNKNOWN:` markers rather than guessing
4. **Language** — respond in the same language as the raw requirement (Vietnamese or English)
5. **One file per phase** — save working docs incrementally; don't wait until phase 05
