# Leave – Test Scenarios

## Module Overview

The Leave module supports employee leave applications, leave records, entitlement management, leave approvals, reports, and leave configuration.

## Test Scenarios

| Scenario ID | Test Scenario | Expected Result |
|---|---|---|
| TS-LEAVE-001 | Verify that the Leave module is accessible to an authorized user | Leave module should be displayed |
| TS-LEAVE-002 | Verify the Leave List page | Leave records and available filters should be displayed |
| TS-LEAVE-003 | Verify applying for leave with valid details | Leave application should be submitted successfully |
| TS-LEAVE-004 | Verify leave application with mandatory fields left empty | Required field validations should be displayed |
| TS-LEAVE-005 | Verify leave application without selecting a leave type | Required field validation should be displayed |
| TS-LEAVE-006 | Verify leave application using a valid date range | Selected leave dates should be accepted |
| TS-LEAVE-007 | Verify leave application with an invalid date range | Invalid date selection should be prevented or appropriate validation should be displayed |
| TS-LEAVE-008 | Verify leave application with a start date later than the end date | Application should not be submitted with an invalid date range |
| TS-LEAVE-009 | Verify leave application with a date range exceeding the available leave balance | Application should follow the configured leave balance rules |
| TS-LEAVE-010 | Verify leave records using available search filters | Matching leave records should be displayed |
| TS-LEAVE-011 | Verify leave records for a selected employee | Records for the selected employee should be displayed |
| TS-LEAVE-012 | Verify leave application status after submission | Appropriate application status should be displayed |
| TS-LEAVE-013 | Verify approval of a pending leave application | Leave status should be updated to the approved state |
| TS-LEAVE-014 | Verify rejection of a pending leave application | Leave status should be updated to the rejected state |
| TS-LEAVE-015 | Verify leave cancellation where the action is available | Leave application should be cancelled successfully |
| TS-LEAVE-016 | Verify leave balance information | Available leave balance should be displayed correctly |
| TS-LEAVE-017 | Verify leave records after status changes | Updated leave status should be reflected in the leave records |
| TS-LEAVE-018 | Verify leave actions for users without required permissions | Restricted actions should not be available or should be denied |
| TS-LEAVE-019 | Verify adding leave entitlement for an employee | Leave entitlement should be added successfully |
| TS-LEAVE-020 | Verify viewing leave entitlements for a selected employee | Selected employee's entitlement details should be displayed |
| TS-LEAVE-021 | Verify viewing leave entitlements for the logged-in user | Logged-in user's entitlement details should be displayed |
| TS-LEAVE-022 | Verify generating leave entitlement and usage reports | Reports should display details based on the selected report criteria |
| TS-LEAVE-023 | Verify Leave Period configuration | Leave period configuration details should be displayed |
| TS-LEAVE-024 | Verify Leave Types configuration | Configured leave types and available actions should be displayed |
| TS-LEAVE-025 | Verify Work Week configuration | Configured working days and available options should be displayed |
| TS-LEAVE-026 | Verify Holidays configuration | Configured holidays and available actions should be displayed |
| TS-LEAVE-027 | Verify assigning leave to an employee | Leave should be assigned successfully to the selected employee |
| TS-LEAVE-028 | Verify My Leave page for Admin and Employee | Logged-in user's leave records should be displayed |

