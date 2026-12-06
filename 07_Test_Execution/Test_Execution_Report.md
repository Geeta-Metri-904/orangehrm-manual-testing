# Test Execution Report – OrangeHRM

## 1. Execution Overview

This document tracks the execution status of OrangeHRM manual test cases.

| Item | Details |
|---|---|
| Application | OrangeHRM Open Source Demo |
| Testing Type | Manual Testing |
| Execution Environment | Public Demo |
| Browser | Google Chrome |
| Project Status | In Progress |

## 2. Module-wise Execution Status

| Module | Total Cases | PASS | FAIL | BLOCKED | NOT RUN |
|---|---:|---:|---:|---:|---:|
| Login | 13 | 0 | 0 | 0 | 13 |
| PIM | 12 | 11 | 0 | 1 | 0 |
| Admin | 17 | 0 | 0 | 0 | 17 |
| Leave | 17 | 0 | 0 | 0 | 17 |
| Recruitment | 18 | 0 | 0 | 0 | 18 |
| **Total** | **77** | **11** | **0** | **1** | **65** |

## 3. PIM Execution Details

The following PIM test cases have been executed.

| Test Case ID | Description | Status |
|---|---|---|
| TC_PIM_001 | Verify Employee List | PASS |
| TC_PIM_002 | Verify Employee Creation | PASS |
| TC_PIM_003 | Verify Mandatory Field Validation | PASS |
| TC_PIM_004 | Search Employee by Name | PASS |
| TC_PIM_005 | Search Employee by Employee ID | PASS |
| TC_PIM_006 | Search with No Matching Record | PASS |
| TC_PIM_007 | Verify Employee Details | PASS |
| TC_PIM_008 | Update Employee Information | PASS |
| TC_PIM_009 | Verify Updated Information | PASS |
| TC_PIM_010 | Cancel Employee Creation | PASS |
| TC_PIM_011 | Verify Pagination | PASS |
| TC_PIM_012 | Verify Employee Operations by Permissions | BLOCKED |

**Blocked Reason:** Restricted user account was unavailable for permission verification.

## 4. Execution Details for Other Modules

| Module | Execution Status | Remarks |
|---|---|---|
| Login | NOT RUN | Execution pending |
| Admin | NOT RUN | Execution pending |
| Leave | NOT RUN | Execution pending |
| Recruitment | NOT RUN | Execution pending |

## 5. Execution Status Definitions

| Status | Description |
|---|---|
| PASS | Actual result matches expected result |
| FAIL | Actual result differs from expected result |
| BLOCKED | Execution cannot continue due to an access or environment limitation |
| NOT RUN | Test case has not been executed |

## 6. Defect Summary

No defect count is reported here until actual failures are identified and documented.

| Item | Count |
|---|---:|
| Defects Identified | 0 |
| Defects Re-tested | 0 |
| Open Defects | 0 |

## 7. Execution Notes

- Update the module-wise counts after each execution session.
- Record actual results in the corresponding test case file.
- Link failed cases to their defect reports.
- Record blocked cases with the reason.
- Do not mark unexecuted cases as PASS.

**Report Status:** In Progress