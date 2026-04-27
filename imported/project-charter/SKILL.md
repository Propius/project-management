---
name: project-charter
description: Generate and review project charters — scope, stakeholders, milestones, budget, risks, and sponsor sign-off.
origin: local
tags: [project-management, charter, initiation, stakeholders, scope]
version: 1.0.0
---

# Project Charter

Authorizes a project, establishes scope, names key stakeholders, and sets high-level milestones. Created at project initiation; approved by sponsor before work begins.

## When to Activate

- User says "project charter", "create a charter", or "project initiation"
- User is kicking off a new project and needs a formal authorization document
- User needs to define scope, stakeholders, or milestones for a new initiative
- User asks "what should be in a project charter?"

---

## Template

```markdown
# Project Charter: [Project Name]

**Version:** 1.0  
**Date:** YYYY-MM-DD  
**Prepared By:** [Name, Role]  
**Approved By:** [Sponsor Name, Title]  

---

## 1. Project Overview
Brief (2–3 sentence) description of what the project delivers and why.

## 2. Business Problem / Opportunity
Describe the current pain point or opportunity this project addresses.
- Current state: [what exists today]
- Desired state: [what success looks like]
- Gap: [what is missing or broken]

## 3. Project Objectives
SMART objectives — Specific, Measurable, Achievable, Relevant, Time-bound.

| # | Objective | Success Metric | Target Date |
|---|-----------|---------------|-------------|
| 1 | | | |
| 2 | | | |

## 4. Scope

### In Scope
- [Feature / deliverable 1]
- [Feature / deliverable 2]

### Out of Scope
- [Explicitly excluded items]

## 5. Stakeholders

| Name | Role | Responsibility | Engagement Level |
|------|------|----------------|-----------------|
| | Sponsor | Approve budget & scope | Inform |
| | Project Manager | Day-to-day delivery | Lead |
| | Business Owner | Requirements & UAT | Consult |
| | End Users | Acceptance testing | Consult |

## 6. High-Level Milestones

| Milestone | Target Date | Owner |
|-----------|-------------|-------|
| Project Kickoff | | |
| Requirements Sign-off | | |
| Development Complete | | |
| UAT Complete | | |
| Go-Live | | |
| Post-Launch Review | | |

## 7. Budget Estimate

| Category | Estimated Cost | Notes |
|----------|---------------|-------|
| Labor | | |
| Infrastructure | | |
| Licenses / Tools | | |
| Contingency (10–15%) | | |
| **Total** | | |

## 8. Risks & Constraints

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| | High/Med/Low | High/Med/Low | |

## 9. Assumptions & Dependencies
- Assumption 1
- Dependency 1 (external team, vendor, data source)

## 10. Approvals

| Role | Name | Signature | Date |
|------|------|-----------|------|
| Project Sponsor | | | |
| Project Manager | | | |
| Business Owner | | | |
```

---

## Checklist

- [ ] Problem statement is clear and agreed upon
- [ ] Objectives are SMART with measurable KPIs
- [ ] Scope boundaries are explicit (in AND out)
- [ ] All stakeholders identified with RACI roles
- [ ] Budget has a contingency line
- [ ] Top 3–5 risks documented with mitigations
- [ ] Sponsor signature obtained before work starts

---

## Tips

**SMART Objectives**
```
Specific   → "Reduce invoice processing time" not "improve efficiency"
Measurable → "from 45 min to 10 min per invoice"
Achievable → Validated with the delivery team
Relevant   → Tied to a business KPI (cost, revenue, NPS)
Time-bound → "by Q3 2026"
```

**Scope boundary rule:** If it's not listed under "In Scope", it is out of scope by default. Name exclusions explicitly to avoid scope creep.

**Stakeholder engagement levels:**
- **Lead** — owns decisions and delivery
- **Consult** — input required before decisions
- **Inform** — kept updated, no input needed

---

## Related Skills

- `brd` — next step after charter approval; detailed requirements
- `pm-workflow` — end-to-end project lifecycle and document decision tree
