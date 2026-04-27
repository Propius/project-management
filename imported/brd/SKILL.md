---
name: brd
description: Generate Business Requirements Documents — functional requirements, NFRs, user stories, process flows, integrations, and stakeholder sign-off.
origin: local
tags: [project-management, brd, requirements, functional, user-stories, acceptance-criteria]
version: 1.0.0
---

# Business Requirements Document (BRD)

Translates business needs into structured requirements that technical teams can design and build from. Written after project charter approval; signed off by business owner and technical lead before development begins.

## When to Activate

- User says "BRD", "business requirements document", or "requirements document"
- User asks to document "functional requirements" or "non-functional requirements"
- User needs to write "user stories", "acceptance criteria", or "Given/When/Then"
- User is defining AS-IS / TO-BE process flows
- User asks "what should be in a BRD?"

---

## Template

```markdown
# Business Requirements Document (BRD)
## [Project / Feature Name]

**Version:** 1.0  
**Status:** Draft | In Review | Approved  
**Date:** YYYY-MM-DD  
**Author:** [Name]  
**Reviewers:** [Names]  

---

## 1. Executive Summary
One paragraph: what is being built, why, and the expected business outcome.

## 2. Business Context

### 2.1 Background
Describe the business domain and current processes.

### 2.2 Problem Statement
What specific problem or opportunity drives this project?

### 2.3 Business Goals
| Goal | Metric | Baseline | Target |
|------|--------|----------|--------|
| Reduce processing time | Minutes per transaction | 45 min | 10 min |

## 3. Stakeholder Analysis

| Stakeholder | Role | Interest | Need |
|-------------|------|----------|------|
| | | | |

## 4. Functional Requirements

### Requirement Format
**FR-[nn]**: [Requirement statement — "The system shall..."]  
**Priority**: Must Have / Should Have / Nice to Have  
**Acceptance Criteria**:  
- Given [context], when [action], then [expected result]

### 4.1 [Feature Area 1]

**FR-01**: The system shall allow users to [action].  
**Priority**: Must Have  
**Acceptance Criteria**:  
- Given [context], when [action], then [expected result]
- Given [context], when [edge case], then [expected result]

**FR-02**: ...

### 4.2 [Feature Area 2]
...

## 5. Non-Functional Requirements

| Category | Requirement | Metric |
|----------|-------------|--------|
| Performance | Page load time | < 2 seconds (95th percentile) |
| Availability | System uptime | 99.5% excluding maintenance |
| Security | Authentication | MFA required for admin roles |
| Scalability | Concurrent users | Support 500 simultaneous |
| Compliance | Data residency | Data stored in [region] |

## 6. User Stories Summary

| ID | As a... | I want to... | So that... | Priority |
|----|---------|-------------|-----------|---------|
| US-01 | | | | |

## 7. Business Process Flows

### 7.1 [Process Name] — AS-IS (Current State)
```
Step 1 → Step 2 → Decision → Step 3a / Step 3b → End
```

### 7.2 [Process Name] — TO-BE (Future State)
```
Step 1 → Step 2 → Automated Step → End
```

## 8. Data Requirements

| Data Element | Source | Format | Validation Rules |
|-------------|--------|--------|-----------------|
| Customer ID | CRM | String (8 chars) | Alphanumeric only |

## 9. Integration Requirements

| System | Direction | Method | Data Exchanged | Frequency |
|--------|-----------|--------|---------------|-----------|
| CRM | Inbound | REST API | Customer records | Real-time |

## 10. Constraints & Assumptions
- Constraint: [e.g., Must use existing SSO provider]
- Assumption: [e.g., Users have modern browser (Chrome 90+)]

## 11. Open Issues & Decisions Log

| # | Issue | Owner | Status | Resolution |
|---|-------|-------|--------|------------|
| 1 | | | Open | |

## 12. Glossary

| Term | Definition |
|------|-----------|
| | |

## 13. Sign-off

| Role | Name | Date | Signature |
|------|------|------|-----------|
| Business Owner | | | |
| IT Lead | | | |
| QA Lead | | | |
```

---

## Checklist

- [ ] Every requirement has a unique ID (FR-nn)
- [ ] Every requirement has testable acceptance criteria (Given/When/Then)
- [ ] Non-functional requirements have measurable thresholds
- [ ] MoSCoW priority assigned to all requirements
- [ ] All integrations and data flows documented
- [ ] Open issues tracked with owners and due dates
- [ ] Signed off by business owner AND technical lead before dev starts

---

## MoSCoW Priority Guide

| Priority | Meaning | Rule of thumb |
|----------|---------|--------------|
| **Must Have** | Project fails without this | Include in MVP |
| **Should Have** | High value, workaround exists | Include if capacity allows |
| **Could Have** | Nice to have, low cost | Defer to later sprint |
| **Won't Have** | Explicitly out of scope this cycle | Document to prevent scope creep |

## Acceptance Criteria Pattern (Given/When/Then)

```
Given  [the precondition / system state]
When   [the user action or event]
Then   [the expected observable outcome]

Example:
Given  the user is logged in as an Admin
When   they click "Export" on the Orders list
Then   a CSV file downloads within 3 seconds containing all visible rows
```

## Common Non-Functional Requirement Categories

```
Performance     → Response time, throughput, latency
Availability    → Uptime SLA, recovery time objective (RTO)
Security        → Auth method, encryption, audit logging
Scalability     → Peak load, growth headroom
Usability       → WCAG level, browser support, mobile support
Compliance      → GDPR, HIPAA, SOC2, data residency
Maintainability → Logging, monitoring, alerting requirements
```

---

## Related Skills

- `project-charter` — precedes the BRD; defines scope and stakeholders
- `test-scripts` — test cases map 1:1 to FR-nn IDs from this BRD
- `pm-workflow` — end-to-end project lifecycle and document decision tree
