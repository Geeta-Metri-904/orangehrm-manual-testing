# Exploratory Testing Notes – OrangeHRM

## 1. Introduction

This document records exploratory testing activities performed on the OrangeHRM application.

Exploratory testing was performed to understand application behavior, check usability, and identify observations that were not covered by predefined test cases.

## 2. Exploratory Testing Approach

Exploratory testing was performed by navigating through application pages, entering different inputs, checking field validations, and observing application behavior.

The following areas were considered during exploration:

- UI behavior
- Navigation
- Field validations
- Search functionality
- Form submission
- Data consistency
- Error handling
- User permissions

## 3. Exploratory Testing Session Details

Exploratory testing observations for the Login module are documented in `Login_Exploratory_Notes.md`.

The recorded observations cover login validation, UI behavior, password visibility, and browser navigation after logout.

**Test Charter:**

Describe the functionality or area to explore.

**Areas Explored:**

1. Record the first area explored.
2. Record the next area explored.
3. Record additional areas explored.

**Observations:**

Record actual application behavior.

**Issues Identified:**

Record reproducible issues, if any.

**Related Defect IDs:**

Add defect IDs if issues are reported.

**Evidence:**

Add screenshot references from `13_Evidence/`.

**Session Conclusion:**

Summarize the actual findings from the session.

---

## 4. Exploratory Testing Coverage

| Module | Areas to Explore |
|---|---|
| Login | Empty fields, invalid inputs, logout, browser navigation |
| Dashboard | Navigation, widgets, page display |
| PIM | Employee search, form behavior, field validations, navigation |
| Admin | User search, role selection, status changes |
| Leave | Date selection, leave application, available actions |
| Recruitment | Candidate forms, resume upload, candidate actions |
| Time | Available time-related screens and actions |
| My Info | Personal information display and available updates |

## 5. Exploratory Testing Guidelines

- Explore one functionality at a time.
- Record the steps performed.
- Capture actual behavior.
- Use synthetic test data.
- Avoid modifying unrelated shared demo records.
- Capture screenshots for important findings.
- Report reproducible issues separately.
- Do not record assumptions as confirmed defects.

## 6. Exploratory Testing Summary

| Session ID | Module | Findings | Status |
|---|---|---|---|
| ET-001 | Login | 4 observations documented | Completed |