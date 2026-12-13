# Requirements Traceability Matrix – OrangeHRM

## 1. Introduction

The Requirements Traceability Matrix (RTM) maps functional requirements to their corresponding test cases.

It helps verify that the identified requirements have been covered by test cases and provides visibility into their execution status.

## 2. Login Module

| Requirement ID | Test Case ID | Execution Status |
|---|---|---|
| FR-LOGIN-001 | TC-LOGIN-001 | PASS |
| FR-LOGIN-002 | TC-LOGIN-002 | PASS |
| FR-LOGIN-003 | TC-LOGIN-003, TC-LOGIN-004, TC-LOGIN-005 | PASS |
| FR-LOGIN-004 | TC-LOGIN-006, TC-LOGIN-007, TC-LOGIN-008 | PASS |
| FR-LOGIN-005 | TC-LOGIN-009 | PASS |
| FR-LOGIN-006 | TC-LOGIN-011 | FAIL |
| FR-LOGIN-007 | TC-LOGIN-012 | PASS |
| FR-LOGIN-008 | TC-LOGIN-013 | NEEDS FURTHER VERIFICATION |

## 3. PIM Module

| Requirement ID | Test Case ID | Execution Status |
|---|---|---|
| FR-PIM-001 | TC_PIM_001 | PASS |
| FR-PIM-002 | TC_PIM_002 | PASS |
| FR-PIM-003 | TC_PIM_003 | PASS |
| FR-PIM-004 | TC_PIM_004, TC_PIM_005 | PASS |
| FR-PIM-005 | TC_PIM_007 | PASS |
| FR-PIM-006 | TC_PIM_008 | PASS |
| FR-PIM-007 | TC_PIM_009 | PASS |
| FR-PIM-008 | TC_PIM_013 | PASS |
| FR-PIM-009 | TC_PIM_010 | PASS |
| FR-PIM-010 | TC_PIM_006 | PASS |
| FR-PIM-011 | TC_PIM_011 | PASS |
| FR-PIM-012 | TC_PIM_012 | BLOCKED |

## 4. Admin Module

| Requirement ID | Test Case ID | Execution Status |
|---|---|---|
| FR-ADMIN-001 | TC-ADMIN-001 | PASS |
| FR-ADMIN-002 | TC-ADMIN-002, TC-ADMIN-003 | PASS |
| FR-ADMIN-003 | TC-ADMIN-004, TC-ADMIN-005 | PASS |
| FR-ADMIN-004 | TC-ADMIN-006, TC-ADMIN-007 | PASS |
| FR-ADMIN-005 | TC-ADMIN-008 | PASS |
| FR-ADMIN-006 | TC-ADMIN-009 | PASS |
| FR-ADMIN-007 | TC-ADMIN-010 | PASS |
| FR-ADMIN-008 | TC-ADMIN-011, TC-ADMIN-012 | PASS |
| FR-ADMIN-009 | TC-ADMIN-013 | PASS |
| FR-ADMIN-010 | TC-ADMIN-014 | PASS |
| FR-ADMIN-011 | TC-ADMIN-015 | PASS |
| FR-ADMIN-012 | TC-ADMIN-016 | PASS |
| FR-ADMIN-013 | TC-ADMIN-017 | PASS |
| FR-ADMIN-014 | TC-ADMIN-018 | PASS |

## 5. Leave Module

| Requirement ID | Test Case ID | Execution Status |
|---|---|---|
| FR-LEAVE-001 | TC-LEAVE-001, TC-LEAVE-019 | PASS |
| FR-LEAVE-002 | TC-LEAVE-014 | PASS |
| FR-LEAVE-003 | TC-LEAVE-002, TC-LEAVE-020 | PASS |
| FR-LEAVE-004 | TC-LEAVE-021 | PASS |
| FR-LEAVE-005 | TC-LEAVE-022 | PASS |
| FR-LEAVE-006 | TC-LEAVE-023 | PASS |
| FR-LEAVE-007 | TC-LEAVE-024 | PASS |
| FR-LEAVE-008 | TC-LEAVE-015 | PASS |
| FR-LEAVE-009 | TC-LEAVE-003, TC-LEAVE-025 | PASS |
| FR-LEAVE-010 | TC-LEAVE-004, TC-LEAVE-026 | PASS |
| FR-LEAVE-011 | TC-LEAVE-016 | PASS |
| FR-LEAVE-012 | TC-LEAVE-017 | PASS |
| FR-LEAVE-013 | TC-LEAVE-027 | PASS |
| FR-LEAVE-014 | TC-LEAVE-024, TC-LEAVE-028 | PARTIALLY COVERED |
| FR-LEAVE-015 | TC-LEAVE-030 | PASS |
| FR-LEAVE-016 | TC-LEAVE-005 | PASS |
| FR-LEAVE-017 | TC-LEAVE-006 | PASS |
| FR-LEAVE-018 | TC-LEAVE-007, TC-LEAVE-028 | PASS |
| FR-LEAVE-019 | TC-LEAVE-008 | PASS |
| FR-LEAVE-020 | TC-LEAVE-009, TC-LEAVE-029 | PASS |
| FR-LEAVE-021 | TC-LEAVE-010 | PASS |
| FR-LEAVE-022 | TC-LEAVE-011 | PASS |
| FR-LEAVE-023 | TC-LEAVE-012 | PASS |
| FR-LEAVE-024 | TC-LEAVE-013 | PASS |
| FR-LEAVE-025 | TC-LEAVE-018 | PASS |

Note : - FR-LEAVE-014 is partially covered. TC-LEAVE-024 checks leave balance rules during leave application, and TC-LEAVE-028 checks employee entitlement details. Additional direct verification of available leave balance display is required.

## 6. Recruitment Module

| Requirement ID | Test Case ID | Execution Status |
|---|---|---|
| FR-REC-001 | TC-REC-001 | PASS |
| FR-REC-002 | TC-REC-002 | PASS |
| FR-REC-003 | TC-REC-003, TC-REC-004 | PASS |
| FR-REC-004 | TC-REC-005, TC-REC-006 | PASS |
| FR-REC-005 | TC-REC-007 | PASS |
| FR-REC-006 | TC-REC-008 | PASS |
| FR-REC-007 | TC-REC-009 | PASS |
| FR-REC-008 | TC-REC-010 | PASS |
| FR-REC-009 | TC-REC-011 | PASS |
| FR-REC-010 | TC-REC-012 | PASS |
| FR-REC-011 | TC-REC-013 | PASS |
| FR-REC-012 | TC-REC-014 | PASS |
| FR-REC-013 | TC-REC-015 | PASS |
| FR-REC-014 | TC-REC-016 | PASS |
| FR-REC-015 | TC-REC-018 | PASS |
| FR-REC-016 | TC-REC-017 | PASS |

## 7. Traceability Notes

- Execution status reflects the actual result of the mapped test cases.
- A requirement may be mapped to one or more test cases.
- Failed and blocked test cases remain mapped to their requirements.
- Partially covered requirements are identified separately.
- Requirement mappings should be reviewed whenever requirements or test cases change.

## 8. Coverage Summary

This summary describes requirement-to-test-case coverage, not the number of requirements that passed execution. Execution outcomes are shown separately in the module tables above. A mapped requirement may still have a FAIL, BLOCKED, or NEEDS FURTHER VERIFICATION result.

| Module | Requirements | Requirement-to-Test-Case Mapping |
|---|---:|---|
| Login | 8 | 8 mapped; execution includes 1 FAIL and 1 NEEDS FURTHER VERIFICATION |
| PIM | 12 | 12 mapped; 1 test case is BLOCKED |
| Admin | 14 | 14 mapped; execution statuses recorded |
| Leave | 25 | 24 fully covered; 1 partially covered |
| Recruitment | 16 | 16 mapped; execution statuses recorded |
| **Total** | **75** | **74 fully covered; 1 partially covered** |

