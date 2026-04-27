---
name: test-scripts
description: Generate test scripts, test cases, UAT plans, and defect logs — maps 1:1 to BRD functional requirements.
origin: local
tags: [project-management, testing, test-cases, UAT, QA, acceptance-criteria, test-plan]
version: 1.0.0
---

# Test Scripts

Translates functional requirements (FR-nn) from the BRD into executable test cases. Used by QA and business teams during system testing and UAT.

## When to Activate

- User says "test scripts", "test cases", "test plan", or "test strategy"
- User asks for "UAT", "user acceptance testing", or "acceptance testing"
- User needs to write "test steps", "expected results", or "pass/fail criteria"
- User references "TC-nn", "test case ID", or "test log"
- User asks "how do we test this feature?"

---

## Template

```markdown
# Test Plan
## [Project / Feature Name]

**Version:** 1.0  
**Status:** Draft | In Review | Approved  
**Date:** YYYY-MM-DD  
**Prepared By:** [Name, Role]  
**Test Environment:** [Dev / Staging / UAT]  
**Related BRD:** [BRD document name and version]  

---

## 1. Test Scope

### In Scope
- FR-nn: [Requirement description]
- FR-nn: [Requirement description]

### Out of Scope
- [Explicitly excluded items]

## 2. Test Approach

| Test Type | Coverage | Tools / Method |
|-----------|----------|---------------|
| Happy Path | All FR Must Haves | Manual / Automated |
| Negative / Error | Key FR-nn | Manual |
| Boundary Value | Data entry fields | Manual |
| Integration | External systems | Manual / Postman |
| Performance | NFR thresholds | JMeter / k6 |
| Security | Auth, input validation | OWASP checklist |

## 3. Test Cases

### TC Format

**TC-[nn]**: [Short test case name]  
**Requirement**: FR-nn / US-nn  
**Priority**: Critical / High / Medium / Low  
**Test Type**: Happy Path / Negative / Boundary / Integration / Performance / Security  
**Preconditions**: [System state or data setup required before test]  

| Step | Action | Expected Result | Pass / Fail | Notes |
|------|--------|----------------|-------------|-------|
| 1 | | | | |
| 2 | | | | |

**Post-conditions**: [Expected system state after test]  
**Test Data**: [Specific data values used]  
**Defect Reference**: [Link or ID if failed]  

---

### [Feature Area 1]

**TC-01**: [e.g., Successful user login]  
**Requirement**: FR-01  
**Priority**: Critical  
**Test Type**: Happy Path  
**Preconditions**: User account exists with valid credentials.  

| Step | Action | Expected Result | Pass / Fail | Notes |
|------|--------|----------------|-------------|-------|
| 1 | Navigate to login page | Login form is displayed | | |
| 2 | Enter valid username and password | Fields accept input | | |
| 3 | Click "Login" button | User is redirected to dashboard within 2 seconds | | |
| 4 | Verify displayed user name | Correct user name appears in header | | |

**Post-conditions**: User session is active; audit log records login event.  
**Test Data**: Username: testuser@example.com, Password: ValidPass123!  
**Defect Reference**: —  

---

**TC-02**: [e.g., Login with invalid password]  
**Requirement**: FR-01  
**Priority**: Critical  
**Test Type**: Negative  
**Preconditions**: User account exists.  

| Step | Action | Expected Result | Pass / Fail | Notes |
|------|--------|----------------|-------------|-------|
| 1 | Navigate to login page | Login form is displayed | | |
| 2 | Enter valid username, invalid password | Fields accept input | | |
| 3 | Click "Login" button | Error message displayed: "Invalid credentials" | | |
| 4 | Verify no session created | User remains on login page | | |

**Post-conditions**: No session created; failed attempt logged.  
**Test Data**: Username: testuser@example.com, Password: WrongPass  
**Defect Reference**: —  

---

### [Feature Area 2]
*Add TC-03, TC-04... following the same format*

---

## 4. UAT Sign-Off Summary

| TC-ID | Test Case Name | Requirement | Tester | Date | Status | Defect ID |
|-------|---------------|-------------|--------|------|--------|-----------|
| TC-01 | | FR-nn | | | Pass / Fail / Blocked | |
| TC-02 | | FR-nn | | | | |

**Total Test Cases:** ___  
**Passed:** ___ | **Failed:** ___ | **Blocked:** ___  
**Pass Rate:** ___%  

## 5. Defect Log

| ID | TC-ID | Severity | Description | Steps to Reproduce | Status | Assigned To | Resolution |
|----|-------|----------|-------------|-------------------|--------|-------------|------------|
| D-01 | | Critical / High / Medium / Low | | | Open / Fixed / Closed | | |

## 6. UAT Approval

| Role | Name | Signature | Date |
|------|------|-----------|------|
| Business Owner | | | |
| QA Lead | | | |
| IT Lead | | | |
```

---

## Checklist

- [ ] Every test case has a unique TC-nn ID
- [ ] Every TC maps to a BRD requirement (FR-nn or US-nn)
- [ ] Priority assigned (Critical / High / Medium / Low)
- [ ] Test type labeled (Happy Path / Negative / Boundary / etc.)
- [ ] Preconditions and post-conditions documented
- [ ] Test data specified (no vague "valid data" — use real values)
- [ ] All FR Must Haves have at least one happy-path TC
- [ ] All FR Must Haves have at least one negative/error TC
- [ ] UAT sign-off table completed before go-live

---

## Test Category Guide

| Category | Purpose | Example |
|----------|---------|---------|
| **Happy Path** | Verify the primary success flow | Valid login succeeds |
| **Negative** | Verify system handles invalid input gracefully | Login with wrong password shows error |
| **Boundary Value** | Test at limits of allowed input | Max 255-char username accepted; 256-char rejected |
| **Integration** | Verify data flows between systems | Order created in system updates CRM record |
| **Performance** | Verify NFR thresholds under load | Page loads < 2s at 500 concurrent users |
| **Security** | Verify auth, authorization, input validation | SQL injection attempt returns error, not data |

---

## Severity Guide

| Severity | Definition | Example |
|----------|-----------|---------|
| **Critical** | System crash, data loss, or security breach | Login allows any password |
| **High** | Core feature broken, no workaround | Cannot save a form |
| **Medium** | Feature partially broken, workaround exists | Export missing one column |
| **Low** | Cosmetic or minor UX issue | Button label has typo |

---

## Related Skills

- `brd` — source of FR-nn requirements that test cases map to
- `training-manual` — written after tests pass; describes confirmed behavior
- `pm-workflow` — end-to-end project lifecycle and document decision tree
