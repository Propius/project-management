---
name: pm-workflow
description: Project management lifecycle workflow — decision tree for choosing the right PM document (charter, BRD, test scripts, training manual) at each project phase.
origin: local
tags: [project-management, workflow, lifecycle, decision-tree, document-selection]
version: 1.0.0
---

# PM Workflow

Maps the end-to-end project lifecycle and tells you which document to produce at each phase. Use this skill when you need to know *what* to write next, then switch to the focused skill for *how* to write it.

## When to Activate

- User asks "what document do I need" or "what should I write next"
- User says "project lifecycle", "pm workflow", or "project phases"
- User asks "where do we start" on a new project
- User needs to understand the sequence of deliverables from initiation to go-live
- User asks "what is the difference between a charter and a BRD?"

---

## Project Lifecycle Overview

```
Phase 1: Initiation
  └─► Project Charter
        ↓ (approved by sponsor)

Phase 2: Requirements
  └─► Business Requirements Document (BRD)
        ↓ (signed off by business owner + IT lead)

Phase 3: Build & Development
  └─► [Development team delivers]
        ↓ (code complete)

Phase 4: Testing
  └─► Test Scripts (UAT)
        ↓ (UAT passed, sign-off obtained)

Phase 5: Training & Deployment
  └─► Training Manual
        ↓ (users trained)

Phase 6: Go-Live & Close
  └─► Post-Launch Review
```

---

## Document Decision Tree

**Start here → answer each question:**

```
Q1: Is this a brand-new project or initiative?
  YES → Write a Project Charter first (go to Skill: project-charter)
  NO  → Skip to Q2

Q2: Have requirements been formally documented?
  NO  → Write a BRD (go to Skill: brd)
  YES → Skip to Q3

Q3: Have test cases been written for these requirements?
  NO  → Write Test Scripts (go to Skill: test-scripts)
  YES → Skip to Q4

Q4: Have end users been trained on the system?
  NO  → Write a Training Manual (go to Skill: training-manual)
  YES → All core documents complete ✓
```

---

## Document Summary

| Document | Phase | Purpose | Audience | Signed Off By |
|----------|-------|---------|----------|--------------|
| **Project Charter** | Initiation | Authorizes the project; defines scope, stakeholders, budget, risks | Sponsor, PM, Business Owner | Project Sponsor |
| **BRD** | Requirements | Defines what the system must do (functional + non-functional requirements) | IT, QA, Business Owner | Business Owner + IT Lead |
| **Test Scripts** | Testing (UAT) | Verifiable test cases mapped to BRD requirements | QA, Business Users | QA Lead + Business Owner |
| **Training Manual** | Training | Step-by-step instructions for end users | End Users, Trainers | Business Owner |

---

## Document Relationships

```
Project Charter
  │  defines scope and stakeholders
  ▼
BRD (FR-nn requirements)
  │  maps requirements to test cases
  ▼
Test Scripts (TC-nn, references FR-nn)
  │  confirms system behavior
  ▼
Training Manual (describes confirmed behavior)
```

- Charter → BRD: The charter's "In Scope" section defines the boundary for BRD requirements.
- BRD → Test Scripts: Every FR-nn Must Have requirement needs at least one TC.
- Test Scripts → Training Manual: Only document behavior that has passed UAT.

---

## When to Use Each Skill

| Situation | Skill to Use |
|-----------|-------------|
| Starting a new project, need sponsor approval | `project-charter` |
| Charter approved, need to document requirements | `brd` |
| Build complete, need UAT test cases | `test-scripts` |
| UAT passed, need to train users | `training-manual` |
| Unsure which document is needed next | `pm-workflow` (this skill) |

---

## Common Mistakes

| Mistake | Consequence | Fix |
|---------|------------|-----|
| Skipping the charter and jumping to BRD | Scope creep; no sponsor alignment | Always get charter approved first |
| Writing test cases before BRD is signed off | Tests change when requirements change | Freeze requirements first |
| Writing training manual before UAT | Manual describes unconfirmed behavior | Complete UAT sign-off first |
| Treating BRD as optional for small projects | Misaligned expectations, rework | Even small projects need documented requirements |

---

## Related Skills

- `project-charter` — Phase 1: project initiation and sponsor authorization
- `brd` — Phase 2: functional and non-functional requirements
- `test-scripts` — Phase 4: UAT test cases mapped to BRD requirements
- `training-manual` — Phase 5: end-user documentation
