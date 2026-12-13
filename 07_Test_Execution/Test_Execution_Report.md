# Test Execution Report – OrangeHRM

## 1. Execution Overview

This document tracks the execution status of OrangeHRM manual test cases.

| Item | Details |
|---|---|
| Application | OrangeHRM Open Source Demo |
| Testing Type | Manual Testing |
| Execution Environment | Public Demo |
| Browser | Google Chrome |
| Execution Period | Not recorded in the execution records |
| Project Status | Execution documented; outstanding items remain |

**Date Note:** Individual execution dates were not recorded consistently in the available test case documentation. Therefore, no overall execution start or end date is stated in this report.

## 2. Module-wise Execution Summary

| Module | Total Cases | PASS | FAIL | BLOCKED | NEEDS FURTHER VERIFICATION | NOT RUN |
|---|---:|---:|---:|---:|---:|---:|
| Login | 13 | 11 | 1 | 0 | 1 | 0 |
| PIM | 13 | 12 | 0 | 1 | 0 | 0 |
| Admin | 18 | 18 | 0 | 0 | 0 | 0 |
| Leave | 30 | 30 | 0 | 0 | 0 | 0 |
| Recruitment | 18 | 18 | 0 | 0 | 0 | 0 |
| **Total** | **92** | **89** | **1** | **1** | **1** | **0** |

**Execution Status:** All 92 test cases have a recorded status. Of these, 90 have a definitive PASS or FAIL result. One test case is BLOCKED due to an access limitation, and one requires further verification.

**Outstanding Items:**
- TC-LOGIN-011 – FAIL: Password reset request failed in the public demo environment.
- TC_PIM_012 – BLOCKED: A restricted user account was unavailable.
- TC-LOGIN-013 – NEEDS FURTHER VERIFICATION: Browser Back navigation after logout requires additional validation.

## 3. Login Execution Details

| Test Case ID | Description | Status |
|---|---|---|
| TC-LOGIN-011 | Password reset request | FAIL |
| TC-LOGIN-013 | Browser Back after logout | NEEDS FURTHER VERIFICATION |

The remaining 11 Login test cases passed.

**Note:** The password reset failure is documented in the defect log. Further confirmation is required to determine whether it is an application issue or a limitation of the public demo email configuration.

## 4. PIM Execution Details

| Test Case ID | Description | Status |
|---|---|---|
| TC_PIM_001 to TC_PIM_011 | Employee management and list operations | PASS |
| TC_PIM_012 | Verify Employee Operations Based on User Permissions | BLOCKED |
| TC_PIM_013 | Verify Employee Search with Invalid Input | PASS |

**Blocked Reason:** Restricted user account was unavailable for permission verification.

## 5. Admin Execution Details

| Test Case ID | Description | Status |
|---|---|---|
| TC-ADMIN-001 to TC-ADMIN-018 | Admin user management test cases | PASS |

## 6. Leave Execution Details

All 30 Leave test cases have been executed.

| Role | Total | Passed | Failed |
|---|---:|---:|---:|
| Admin | 18 | 18 | 0 |
| Employee | 12 | 12 | 0 |
| **Total** | **30** | **30** | **0** |

**Leave Module Result:** All 30 test cases passed.

## 7. Recruitment Execution Details

All 18 Recruitment test cases have been executed and passed.

| Metric | Count |
|---|---:|
| Total Test Cases | 18 |
| Passed | 18 |
| Failed | 0 |

## 8. Defect Summary

| Item | Count |
|---|---:|
| Defects Identified | 1 |
| Defects Re-tested | 0 |
| Open Defects | 1 |

The password reset issue is documented in the GitHub defect log and remains open for further confirmation.

## 9. Execution Status Definitions

| Status | Description |
|---|---|
| PASS | Actual result matches expected result |
| FAIL | Actual result differs from expected result |
| BLOCKED | Execution cannot continue due to an access or environment limitation |
| NEEDS FURTHER VERIFICATION | Additional verification is required before confirming the result |
| NOT RUN | Test case has not been executed |

## 10. Execution Notes

- Execution results were recorded in the respective module test case files.
- The failed Login test case is linked to GitHub Issue #1.
- PIM permission testing was blocked because a restricted user account was unavailable.
- The Login browser Back navigation case requires further verification.
- Regression test execution results are documented separately in the Regression Suite.

**Report Status:** Final – Outstanding verification items documented.