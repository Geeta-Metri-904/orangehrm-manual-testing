# Leave – Test Scenarios

## Module Overview

The Leave module supports employee leave applications, leave records, entitlement management, leave approvals, reports, and leave configuration.

## Test Scenarios

| Scenario ID | Requirement ID | Test Scenario | Expected Result |
|---|---|---|---|
| TS-LEAVE-001 | FR-LEAVE-001 | Verify Apply Leave page access as Admin | Apply Leave page should be displayed |
| TS-LEAVE-002 | FR-LEAVE-003 | Verify Admin can apply for own leave | Leave application should be submitted successfully |
| TS-LEAVE-003 | FR-LEAVE-009 | Verify Admin My Leave page | Admin's own leave records should be displayed |
| TS-LEAVE-004 | FR-LEAVE-010 | Verify Admin leave application status | Current leave application status should be displayed correctly |
| TS-LEAVE-005 | FR-LEAVE-016 | Verify adding leave entitlement for an employee | Leave entitlement should be added successfully |
| TS-LEAVE-006 | FR-LEAVE-017 | Verify Employee Entitlements page | Selected employee's leave entitlement details should be displayed |
| TS-LEAVE-007 | FR-LEAVE-018 | Verify Admin My Entitlements page | Admin's own leave entitlement details should be displayed |
| TS-LEAVE-008 | FR-LEAVE-019 | Verify leave entitlement and usage report | Report should display details based on the selected employee and criteria |
| TS-LEAVE-009 | FR-LEAVE-020 | Verify My Leave Entitlements and Usage Report as Admin | Admin's leave entitlement and usage details should be displayed |
| TS-LEAVE-010 | FR-LEAVE-021 | Verify Leave Period configuration | Leave period configuration details should be displayed |
| TS-LEAVE-011 | FR-LEAVE-022 | Verify Leave Types configuration | Configured leave types and available management options should be displayed |
| TS-LEAVE-012 | FR-LEAVE-023 | Verify Work Week configuration | Configured working days and available options should be displayed |
| TS-LEAVE-013 | FR-LEAVE-024 | Verify Holidays configuration | Configured holidays and available management options should be displayed |
| TS-LEAVE-014 | FR-LEAVE-002 | Verify Leave List page as Admin | Leave List page should display available filters and employee leave records |
| TS-LEAVE-015 | FR-LEAVE-008 | Verify search using Leave List filters | Leave records matching the selected criteria should be displayed |
| TS-LEAVE-016 | FR-LEAVE-011 | Verify approval of employee leave application | Leave application should be approved and its status should be updated |
| TS-LEAVE-017 | FR-LEAVE-012 | Verify rejection of employee leave application | Leave application should be rejected and its status should be updated |
| TS-LEAVE-018 | FR-LEAVE-025 | Verify Assign Leave functionality | Leave should be assigned successfully to the selected employee |
| TS-LEAVE-019 | FR-LEAVE-001 | Verify Apply Leave page access as Employee | Apply Leave page should be displayed with available leave types and application fields |
| TS-LEAVE-020 | FR-LEAVE-003 | Verify applying for leave with valid details | Leave application should be submitted successfully |
| TS-LEAVE-021 | FR-LEAVE-004 | Verify mandatory field validation during leave application | Required field validations should be displayed and submission should be prevented |
| TS-LEAVE-022 | FR-LEAVE-005 | Verify leave application without selecting a leave type | Leave application should not be submitted without selecting a leave type |
| TS-LEAVE-023 | FR-LEAVE-006 | Verify leave application with an invalid date range | Invalid date range should not be accepted |
| TS-LEAVE-024 | FR-LEAVE-007, FR-LEAVE-014 | Verify leave application exceeding available balance | Application should follow the configured leave balance rules |
| TS-LEAVE-025 | FR-LEAVE-009 | Verify My Leave page as Employee | Employee's own leave records should be displayed |
| TS-LEAVE-026 | FR-LEAVE-010 | Verify submitted leave application status | Submitted leave application and its current status should be displayed correctly |
| TS-LEAVE-027 | FR-LEAVE-013 | Verify leave cancellation where available | Leave application should be cancelled and the updated status should be displayed |
| TS-LEAVE-028 | FR-LEAVE-018 | Verify My Entitlements page as Employee | Employee's own leave entitlement details should be displayed |
| TS-LEAVE-029 | FR-LEAVE-020 | Verify My Leave Entitlements and Usage Report as Employee | Logged-in employee's leave entitlement and usage details should be displayed |
| TS-LEAVE-030 | FR-LEAVE-015 | Verify Employee cannot access another employee's leave records | Employee should only be able to view their own leave records |

## Scenario Coverage

The scenarios cover Admin and Employee leave workflows, including leave application, leave approval and rejection, leave cancellation, leave entitlement management, reports, configuration, and employee-level access restrictions.

Detailed test cases are maintained in `05_Test_Cases/Leave_Test_Cases.md`.