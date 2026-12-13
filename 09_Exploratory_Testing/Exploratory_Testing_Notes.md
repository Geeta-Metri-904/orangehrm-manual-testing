# Exploratory Testing Notes – OrangeHRM

## 1. Introduction

This document records exploratory testing activities performed on the OrangeHRM application.

Exploratory testing was used to understand application behavior, review usability, and identify observations beyond the predefined test cases.

## 2. Exploratory Testing Approach

The Login module was explored by:

- Checking login page behavior.
- Submitting the form with empty fields.
- Reviewing mandatory field indicators.
- Checking password field behavior.
- Verifying navigation after logout.

## 3. Exploratory Testing Sessions

| Session ID | Module | Focus Area | Findings | Status |
|---|---|---|---|---|
| ET-001 | Login | Login validation, UI behavior, password visibility, and browser navigation after logout | 4 observations documented | Completed |

Detailed observations are maintained in [Login Exploratory Testing Notes](Login_Exploratory_Notes.md).

## 4. Exploratory Testing Observations

The following observations were recorded:

| Observation ID | Description | Classification |
|---|---|---|
| OBS-LOGIN-001 | Login button remains enabled when both fields are empty | Usability observation |
| OBS-LOGIN-002 | Mandatory field indicators are not visible | UI/usability observation |
| OBS-LOGIN-003 | Password visibility option is not available | Usability enhancement |
| OBS-LOGIN-004 | Previous page appears after logout when browser Back is clicked | Needs further verification |

These observations are not all confirmed defects. Their classifications are documented in the detailed Login notes.

## 5. Additional Module Coverage

Login was the module for which exploratory observations were documented in this project.

Dashboard, Time, My Info, and other modules were not recorded as completed exploratory sessions in this document.

## 6. Exploratory Testing Guidelines

- Record actual application behavior.
- Use synthetic test data.
- Capture evidence for important observations.
- Avoid modifying unrelated shared demo records.
- Report reproducible defects separately.
- Do not classify usability observations as confirmed defects without requirement confirmation.

## 7. Conclusion

One exploratory testing session was documented for the Login module, with four observations.

The findings are maintained separately from the predefined test case execution results.