---
name: training-manual
description: Generate end-user training manuals, user guides, and quick-reference cards for software systems and business processes.
origin: local
tags: [project-management, training, user-guide, documentation, onboarding, quick-reference]
version: 1.0.0
---

# Training Manual

Produces step-by-step instructional documentation for end users. Written after UAT passes; delivered before go-live or alongside a new feature release.

## When to Activate

- User says "training manual", "user manual", "user guide", or "end-user documentation"
- User asks to "write instructions" or "document how to use" a feature or system
- User needs "onboarding material", "SOPs", or "standard operating procedures"
- User asks for a "quick reference card", "cheat sheet", or "job aid"
- User says "how do we train users on this?"

---

## Template

```markdown
# Training Manual
## [System / Feature Name]

**Version:** 1.0  
**Audience:** [e.g., End Users / Administrators / Finance Team]  
**Date:** YYYY-MM-DD  
**Prepared By:** [Name, Role]  
**Related BRD:** [BRD document name and version]  

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [System Access & Login](#2-system-access--login)
3. [Module: Feature Name A](#3-module-feature-name-a)
4. [Module: Feature Name B](#4-module-feature-name-b)
5. [Quick Reference](#5-quick-reference)
6. [Troubleshooting](#6-troubleshooting)
7. [FAQs](#7-faqs)
8. [Glossary](#8-glossary)
9. [Support Contacts](#9-support-contacts)

---

## 1. Introduction

### 1.1 Purpose
What this system or feature does and why it matters to the reader.

### 1.2 Who This Guide Is For
Describe the intended audience and assumed knowledge level.

### 1.3 How to Use This Guide
- Read Sections 2–4 sequentially for initial setup.
- Use Section 5 (Quick Reference) for day-to-day tasks.
- Refer to Section 6 (Troubleshooting) for common errors.

### 1.4 Conventions Used

| Convention | Meaning |
|------------|---------|
| **Bold** | UI button or field label |
| `Code font` | Value to type exactly |
| > TIP | Helpful hint |
| > WARNING | Action that may have consequences |

---

## 2. System Access & Login

### 2.1 Requirements
- Browser: Chrome 90+ / Firefox 88+ / Edge 90+
- URL: `https://[system-url]`
- Account: Request access from [Team/Person]

### 2.2 Logging In

1. Open your browser and navigate to `https://[system-url]`.
2. Enter your **Email Address** in the username field.
3. Enter your **Password**.
4. Click **Log In**.
5. If MFA is enabled, enter the 6-digit code from your authenticator app.

> TIP: Bookmark the URL for quick access. Sessions expire after [X] hours of inactivity.

### 2.3 Logging Out

1. Click your **Profile icon** in the top-right corner.
2. Select **Log Out**.

> WARNING: Always log out on shared computers to protect your account.

---

## 3. Module: [Feature Name A]

### 3.1 Overview
One paragraph explaining what this module does and when users will use it.

### 3.2 [Task Name — e.g., Creating a New Record]

**When to use:** [Brief description of the scenario]

**Steps:**

1. From the left navigation, click **[Module Name]**.
2. Click the **+ New** button in the top-right corner.
3. Fill in the required fields:
   - **Field Name 1**: [What to enter and any constraints]
   - **Field Name 2**: [What to enter and any constraints]
4. Click **Save**.
5. A confirmation message appears: *"Record saved successfully."*

> TIP: Fields marked with * are required. The form will not save until all required fields are completed.

**Expected Result:** The new record appears in the list view with status **Draft**.

---

### 3.3 [Task Name — e.g., Editing a Record]

1. Locate the record in the list. Use the **Search** bar or filters to find it.
2. Click the record name to open it.
3. Click **Edit** in the top-right corner.
4. Update the relevant fields.
5. Click **Save**.

> WARNING: Editing a record in **Approved** status will reset it to **Draft** and require re-approval.

---

### 3.4 [Task Name — e.g., Submitting for Approval]

1. Open the record.
2. Verify all fields are complete.
3. Click **Submit for Approval**.
4. The system sends an email notification to the approver.
5. Status changes to **Pending Approval**.

**Expected Result:** Record status updates to **Pending Approval** and is locked from editing.

---

## 4. Module: [Feature Name B]

*Repeat the structure from Section 3 for each additional module.*

---

## 5. Quick Reference

| Task | Where to Go | Key Button |
|------|-------------|-----------|
| Create a new record | [Module] → List View | **+ New** |
| Search for a record | Any list view | **Search bar** |
| Export to CSV | [Module] → List View | **Export** |
| Submit for approval | Record detail view | **Submit for Approval** |
| View approval history | Record detail view | **History** tab |

---

## 6. Troubleshooting

| Problem | Likely Cause | Solution |
|---------|-------------|---------|
| Cannot log in | Incorrect password or locked account | Click **Forgot Password** or contact IT |
| Save button is greyed out | Required field is empty | Check for fields marked with * |
| Record is locked for editing | Record is in Approved status | Contact your manager to revert status |
| Export file is empty | No records match the current filter | Clear all filters and try again |
| Email notification not received | Email in spam folder or wrong address | Check spam; verify email in your profile |

---

## 7. FAQs

**Q: Can I undo a submission?**  
A: No. Once submitted, contact your manager or the approver to reject the submission, which returns it to Draft status.

**Q: Can multiple users edit the same record at the same time?**  
A: No. The system locks a record when one user has it open in Edit mode. A message will display: *"Record is currently being edited by [User Name]."*

**Q: How long are records kept in the system?**  
A: Records are retained for [X years] per [policy/regulation]. Archived records remain searchable but cannot be edited.

---

## 8. Glossary

| Term | Definition |
|------|-----------|
| Record | A single entry in the system (e.g., an order, a request) |
| Draft | Initial status; the record can be edited |
| Pending Approval | Submitted and awaiting manager review |
| Approved | Confirmed by approver; locked from editing |
| Audit Log | Timestamped record of all changes made to a record |

---

## 9. Support Contacts

| Issue Type | Contact | Method |
|------------|---------|--------|
| Login / access issues | IT Help Desk | helpdesk@company.com / ext. 1234 |
| System bugs or errors | IT Help Desk | helpdesk@company.com |
| Process / business questions | [Business Owner Name] | [email] |
| Training questions | [Trainer Name] | [email] |
```

---

## Checklist

- [ ] Audience clearly identified on cover page
- [ ] Table of Contents with section links
- [ ] Every module has an Overview paragraph
- [ ] Every task has numbered steps (not paragraph prose)
- [ ] Every task has an "Expected Result" statement
- [ ] TIP callouts highlight non-obvious shortcuts or best practices
- [ ] WARNING callouts flag actions with irreversible consequences
- [ ] Quick Reference table covers all day-to-day tasks
- [ ] Troubleshooting table covers the top 5 support issues
- [ ] Glossary defines all system-specific terms
- [ ] Support contacts are current and verified

---

## Writing Tips

**Steps vs. prose:**
- Steps use numbered lists. Each step = one action + one expected system response.
- Never combine two actions in one step ("Enter your name and click Save" → split into two steps).

**TIP vs. WARNING:**
```
> TIP: Use when the reader benefits from knowing but won't be harmed by skipping.
> WARNING: Use when skipping or misunderstanding the step causes data loss, status changes, or irreversible consequences.
```

**Audience calibration:**
- For non-technical users: avoid jargon, spell out every click, include screenshots if possible.
- For power users / admins: can reference field names and system concepts without explaining basics.

**Version control:**
- Increment the version number whenever the underlying system changes.
- Note the change in a "Revision History" table at the end if the document is long-lived.

---

## Related Skills

- `test-scripts` — confirms system behavior that the manual describes
- `brd` — source of functional requirements that drove the feature being documented
- `pm-workflow` — end-to-end project lifecycle and document decision tree
