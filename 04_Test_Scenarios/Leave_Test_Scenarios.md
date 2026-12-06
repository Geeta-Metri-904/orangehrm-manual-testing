# Leave – Test Scenarios

## Module Overview

The Leave module supports employee leave-related activities, including leave applications, leave records, and leave status management.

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
| TS-LEAVE-009 | Verify leave application with a date outside the available leave balance | Application should follow the application's leave balance rules |
| TS-LEAVE-010 | Verify leave records using available search filters | Matching leave records should be displayed |
| TS-LEAVE-011 | Verify leave records for a selected employee | Records for the selected employee should be displayed |
| TS-LEAVE-012 | Verify leave application status after submission | Appropriate application status should be displayed |
| TS-LEAVE-013 | Verify approval of a pending leave application | Leave status should be updated to the appropriate approved state |
| TS-LEAVE-014 | Verify rejection of a pending leave application | Leave status should be updated to the appropriate rejected state |
| TS-LEAVE-015 | Verify leave cancellation where the action is available | Leave application should be cancelled successfully |
| TS-LEAVE-016 | Verify leave balance information | Available leave balance should be displayed correctly |
| TS-LEAVE-017 | Verify leave records after status changes | Updated leave status should be reflected in the leave records |
| TS-LEAVE-018 | Verify leave actions for users without required permissions | Restricted actions should not be available or should be denied |

