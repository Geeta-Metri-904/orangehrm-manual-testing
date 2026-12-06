# Leave – Detailed Test Cases

## Module Overview

The Leave module supports leave applications, entitlement management, leave approvals, reports, and leave configuration.

Testing is divided into:
- Admin account testing
- Employee account testing
- Role-based access testing

# A. Admin Test Cases

## Admin – Apply and My Leave

### TC-LEAVE-001: Verify Apply Leave Page as Admin

**Login as:** Admin

**Navigation:** Leave → Apply

**Preconditions:** Admin account is logged in.

**Steps:**
1. Navigate to Leave → Apply.
2. Observe the Apply Leave page.
3. Check the available leave types and application fields.

**Expected Result:** Apply Leave page should be displayed with the available leave types and required fields.

**Actual Result:** Not Executed

**Status:** NOT RUN

### TC-LEAVE-002: Verify Admin Can Apply for Own Leave

**Login as:** Admin

**Navigation:** Leave → Apply

**Preconditions:** Admin has an available leave entitlement.

**Steps:**
1. Navigate to Leave → Apply.
2. Select a leave type.
3. Enter a valid From Date and To Date.
4. Add comments if required.
5. Click Apply.
6. Observe the confirmation message.

**Expected Result:** Leave application should be submitted successfully for the logged-in Admin account.

**Actual Result:** Not Executed

**Status:** NOT RUN

### TC-LEAVE-003: Verify Admin My Leave Page

**Login as:** Admin

**Navigation:** Leave → My Leave

**Preconditions:** Admin account is logged in.

**Steps:**
1. Navigate to Leave → My Leave.
2. Observe the available filters and leave records.

**Expected Result:** My Leave page should display the logged-in Admin's leave records.

**Actual Result:** Not Executed

**Status:** NOT RUN

### TC-LEAVE-004: Verify Admin Leave Application Status

**Login as:** Admin

**Navigation:** Leave → My Leave

**Preconditions:** Admin has submitted a leave application.

**Steps:**
1. Navigate to Leave → My Leave.
2. Search for the submitted leave application.
3. Observe its status.

**Expected Result:** The submitted leave application and its current status should be displayed.

**Actual Result:** Not Executed

**Status:** NOT RUN

## Admin – Entitlements

### TC-LEAVE-005: Verify Adding Leave Entitlement for an Employee

**Login as:** Admin

**Navigation:** Leave → Entitlements → Add

**Preconditions:**
- Employee record exists.
- A leave type is available.

**Steps:**
1. Navigate to Leave → Entitlements → Add.
2. Select the employee.
3. Select a leave type.
4. Enter the entitlement amount.
5. Select the applicable leave period.
6. Click Save.
7. Observe the confirmation message.

**Test Data:**
- Employee: Geeta
- Leave Type: Annual Leave
- Entitlement: 10 days

**Expected Result:** Leave entitlement should be added successfully for the selected employee.

**Actual Result:** Not Executed

**Status:** NOT RUN

### TC-LEAVE-006: Verify Employee Entitlements Page

**Login as:** Admin

**Navigation:** Leave → Entitlements → Employee

**Preconditions:** Leave entitlement exists for an employee.

**Steps:**
1. Navigate to Leave → Entitlements → Employee.
2. Enter the employee details.
3. Click Search.
4. Observe the entitlement records.

**Expected Result:** Entitlement records for the selected employee should be displayed correctly.

**Actual Result:** Not Executed

**Status:** NOT RUN

### TC-LEAVE-007: Verify Admin My Entitlements Page

**Login as:** Admin

**Navigation:** Leave → Entitlements → My Entitlements

**Preconditions:** Admin has a leave entitlement.

**Steps:**
1. Navigate to Leave → Entitlements → My Entitlements.
2. Observe the entitlement details.

**Expected Result:** Entitlement details for the logged-in Admin should be displayed.

**Actual Result:** Not Executed

**Status:** NOT RUN

## Admin – Reports

### TC-LEAVE-008: Verify Leave Entitlements and Usage Report

**Login as:** Admin

**Navigation:** Leave → Reports → Leave Entitlements and Usage Report

**Preconditions:** Leave entitlement records are available.

**Steps:**
1. Navigate to Leave → Reports → Leave Entitlements and Usage Report.
2. Observe the available report filters.
3. Enter the required search criteria.
4. Generate the report.
5. Observe the report results.

**Expected Result:** Leave entitlement and usage report should be generated based on the selected criteria.

**Actual Result:** Not Executed

**Status:** NOT RUN

### TC-LEAVE-009: Verify My Leave Entitlements and Usage Report as Admin

**Login as:** Admin

**Navigation:** Leave → Reports → My Leave Entitlements and Usage Report

**Preconditions:** Admin has leave entitlement or usage records.

**Steps:**
1. Navigate to Leave → Reports → My Leave Entitlements and Usage Report.
2. Generate the report.
3. Observe the displayed details.

**Expected Result:** Report should display the logged-in Admin's leave entitlement and usage details.

**Actual Result:** Not Executed

**Status:** NOT RUN

## Admin – Configure

### TC-LEAVE-010: Verify Leave Period Configuration

**Login as:** Admin

**Navigation:** Leave → Configure → Leave Period

**Steps:**
1. Navigate to Leave → Configure → Leave Period.
2. Observe the current leave period settings.
3. Verify the available configuration options.

**Expected Result:** Leave period configuration should be displayed correctly.

**Actual Result:** Not Executed

**Status:** NOT RUN

### TC-LEAVE-011: Verify Leave Types Configuration

**Login as:** Admin

**Navigation:** Leave → Configure → Leave Types

**Steps:**
1. Navigate to Leave → Configure → Leave Types.
2. Observe the available leave types.
3. Verify the available actions for managing leave types.

**Expected Result:** Configured leave types should be displayed with the available management actions.

**Actual Result:** Not Executed

**Status:** NOT RUN

### TC-LEAVE-012: Verify Work Week Configuration

**Login as:** Admin

**Navigation:** Leave → Configure → Work Week

**Steps:**
1. Navigate to Leave → Configure → Work Week.
2. Observe the configured working days.
3. Verify the available configuration options.

**Expected Result:** Work week settings should be displayed correctly.

**Actual Result:** Not Executed

**Status:** NOT RUN

### TC-LEAVE-013: Verify Holidays Configuration

**Login as:** Admin

**Navigation:** Leave → Configure → Holidays

**Steps:**
1. Navigate to Leave → Configure → Holidays.
2. Observe the configured holidays.
3. Verify the available actions for managing holidays.

**Expected Result:** Configured holidays should be displayed correctly.

**Actual Result:** Not Executed

**Status:** NOT RUN

## Admin – Leave List and Assign Leave

### TC-LEAVE-014: Verify Leave List Page as Admin

**Login as:** Admin

**Navigation:** Leave → Leave List

**Preconditions:** Admin account has access to Leave List.

**Steps:**
1. Navigate to Leave → Leave List.
2. Observe the available filters and leave records.

**Expected Result:** Leave List page should display available filters and employee leave records.

**Actual Result:** Not Executed

**Status:** NOT RUN

### TC-LEAVE-015: Verify Search Using Leave List Filters

**Login as:** Admin

**Navigation:** Leave → Leave List

**Preconditions:** Leave records exist.

**Steps:**
1. Navigate to Leave → Leave List.
2. Enter employee details or other available search criteria.
3. Click Search.
4. Observe the results.

**Expected Result:** Leave records matching the selected criteria should be displayed.

**Actual Result:** Not Executed

**Status:** NOT RUN

### TC-LEAVE-016: Verify Approval of Employee Leave Application

**Login as:** Admin

**Navigation:** Leave → Leave List

**Preconditions:** A pending employee leave application exists.

**Steps:**
1. Navigate to Leave → Leave List.
2. Search for the employee's pending leave application.
3. Select Approve.
4. Confirm the action if prompted.
5. Observe the updated status.

**Expected Result:** Employee leave application should be approved and its status should be updated.

**Actual Result:** Not Executed

**Status:** NOT RUN

### TC-LEAVE-017: Verify Rejection of Employee Leave Application

**Login as:** Admin

**Navigation:** Leave → Leave List

**Preconditions:** A pending employee leave application exists.

**Steps:**
1. Navigate to Leave → Leave List.
2. Search for the employee's pending leave application.
3. Select Reject.
4. Confirm the action if prompted.
5. Observe the updated status.

**Expected Result:** Employee leave application should be rejected and its status should be updated.

**Actual Result:** Not Executed

**Status:** NOT RUN

### TC-LEAVE-018: Verify Assign Leave Functionality

**Login as:** Admin

**Navigation:** Leave → Assign Leave

**Preconditions:** Employee record and suitable leave type are available.

**Steps:**
1. Navigate to Leave → Assign Leave.
2. Select an employee.
3. Select a leave type.
4. Enter the leave dates.
5. Add comments if required.
6. Click Assign.
7. Observe the result.

**Expected Result:** Leave should be assigned successfully to the selected employee.

**Actual Result:** Not Executed

**Status:** NOT RUN

---

# B. Employee Test Cases

## Employee – Apply and My Leave

### TC-LEAVE-019: Verify Apply Leave Page as Employee

**Login as:** Employee

**Navigation:** Leave → Apply

**Preconditions:** Employee account is available.

**Steps:**
1. Log in using the employee account.
2. Navigate to Leave → Apply.
3. Observe the available leave types and application fields.

**Expected Result:** Apply Leave page should be displayed with the available leave types and application fields.

**Actual Result:** Not Executed

**Status:** NOT RUN

### TC-LEAVE-020: Verify Applying for Leave with Valid Details

**Login as:** Employee

**Navigation:** Leave → Apply

**Preconditions:** Employee has an available leave entitlement.

**Steps:**
1. Navigate to Leave → Apply.
2. Select a leave type.
3. Enter a valid From Date and To Date.
4. Add comments if required.
5. Click Apply.
6. Observe the confirmation message.

**Expected Result:** Leave application should be submitted successfully.

**Actual Result:** Not Executed

**Status:** NOT RUN

### TC-LEAVE-021: Verify Mandatory Field Validation During Leave Application

**Login as:** Employee

**Navigation:** Leave → Apply

**Steps:**
1. Navigate to Leave → Apply.
2. Leave the required fields empty.
3. Click Apply.
4. Observe the validation messages.

**Expected Result:** Leave application should not be submitted and required field validations should be displayed.

**Actual Result:** Not Executed

**Status:** NOT RUN

### TC-LEAVE-022: Verify Leave Application Without Selecting Leave Type

**Login as:** Employee

**Navigation:** Leave → Apply

**Steps:**
1. Navigate to Leave → Apply.
2. Leave Leave Type unselected.
3. Enter valid dates.
4. Click Apply.
5. Observe the validation message.

**Expected Result:** Leave application should not be submitted without selecting a leave type.

**Actual Result:** Not Executed

**Status:** NOT RUN

### TC-LEAVE-023: Verify Leave Application with Invalid Date Range

**Login as:** Employee

**Navigation:** Leave → Apply

**Steps:**
1. Navigate to Leave → Apply.
2. Select a leave type.
3. Enter a From Date later than the To Date.
4. Click Apply.
5. Observe the validation message.

**Expected Result:** Invalid date range should not be accepted.

**Actual Result:** Not Executed

**Status:** NOT RUN

### TC-LEAVE-024: Verify Leave Application Exceeding Available Balance

**Login as:** Employee

**Navigation:** Leave → Apply

**Preconditions:** Employee has an available leave balance lower than the requested duration.

**Steps:**
1. Navigate to Leave → Apply.
2. Select a leave type.
3. Select dates exceeding the available balance.
4. Click Apply.
5. Observe the result.

**Expected Result:** Application should follow the configured leave balance rules and display the appropriate result or validation.

**Actual Result:** Not Executed

**Status:** NOT RUN

### TC-LEAVE-025: Verify My Leave Page as Employee

**Login as:** Employee

**Navigation:** Leave → My Leave

**Steps:**
1. Navigate to Leave → My Leave.
2. Observe the available filters and leave records.

**Expected Result:** Employee should be able to view their own leave records.

**Actual Result:** Not Executed

**Status:** NOT RUN

### TC-LEAVE-026: Verify Submitted Leave Application Status

**Login as:** Employee

**Navigation:** Leave → My Leave

**Preconditions:** Employee has submitted a leave application.

**Steps:**
1. Navigate to Leave → My Leave.
2. Search for the submitted application.
3. Observe its status.

**Expected Result:** Submitted leave application and its current status should be displayed correctly.

**Actual Result:** Not Executed

**Status:** NOT RUN

### TC-LEAVE-027: Verify Leave Cancellation Where Available

**Login as:** Employee

**Navigation:** Leave → My Leave

**Preconditions:** An application exists in a status that allows cancellation.

**Steps:**
1. Navigate to Leave → My Leave.
2. Search for the test leave application.
3. Select Cancel if available.
4. Confirm the action if prompted.
5. Observe the updated status.

**Expected Result:** Leave application should be cancelled and the updated status should be displayed.

**Actual Result:** Not Executed

**Status:** NOT RUN

## Employee – Entitlements and Reports

### TC-LEAVE-028: Verify My Entitlements Page as Employee

**Login as:** Employee

**Navigation:** Leave → Entitlements → My Entitlements

**Preconditions:** Leave entitlement has been added for the employee.

**Steps:**
1. Navigate to Leave → Entitlements → My Entitlements.
2. Observe the entitlement details.
3. Verify the leave type and entitlement amount.

**Expected Result:** Employee should be able to view their own leave entitlement details.

**Actual Result:** Not Executed

**Status:** NOT RUN

### TC-LEAVE-029: Verify My Leave Entitlements and Usage Report as Employee

**Login as:** Employee

**Navigation:** Leave → Reports → My Leave Entitlements and Usage Report

**Preconditions:** Employee has leave entitlement or usage records.

**Steps:**
1. Navigate to Leave → Reports → My Leave Entitlements and Usage Report.
2. Generate the report.
3. Observe the displayed details.

**Expected Result:** Report should display the logged-in employee's leave entitlement and usage details.

**Actual Result:** Not Executed

**Status:** NOT RUN

### TC-LEAVE-030: Verify Employee Cannot Access Another Employee's Leave Records

**Login as:** Employee A

**Navigation:** Leave → My Leave

**Preconditions:**
- Employee A and Employee B accounts are available.
- Employee B has leave records.

**Steps:**
1. Log in using Employee A's account.
2. Navigate to Leave → My Leave.
3. Observe the displayed records.
4. Check whether Employee B's leave records are accessible.

**Expected Result:** Employee A should only be able to view their own leave records.

**Actual Result:** Not Executed

**Status:** NOT RUN

---

## Execution Summary

| Section | Test Case Range | Count |
|---|---|---:|
| Admin | TC-LEAVE-001 to TC-LEAVE-018 | 18 |
| Employee | TC-LEAVE-019 to TC-LEAVE-030 | 12 |
| **Total** | | **30** |

**Execution Status:** All test cases are currently NOT RUN.

**Important Notes:**
- Admin's Apply and My Leave options are used to test the Admin account's own leave.
- Employee's Apply and My Leave options are used to test the Employee account's own leave.
- Admin uses Assign Leave to submit leave on behalf of another employee.
- Admin uses Add Entitlements to provide leave balance to an employee.
- Leave List is used by Admin to view and manage employee leave requests.
- Employee should not be able to access another employee's personal leave records.