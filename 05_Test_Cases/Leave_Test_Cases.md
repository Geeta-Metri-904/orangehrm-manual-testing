# Leave – Detailed Test Cases

**Manual execution date:** Sunday, 13 December 2026  
**Environment:** Windows, Google Chrome

## Module Overview

The Leave module supports leave applications, entitlement management, leave approvals, reports, and leave configuration.

Testing is divided into:
- Admin account testing
- Employee account testing
- Role-based access testing

All 30 test cases have been executed.

---

# A. Admin Test Cases

## Admin – Apply and My Leave

### TC-LEAVE-001: Verify Apply Leave Page as Admin

**Requirement ID:** `FR-LEAVE-001`
**Scenario ID:** `TS-LEAVE-001`

**Login as:** Admin

**Navigation:** Leave → Apply

**Preconditions:** Admin account is logged in.

**Steps:**
1. Navigate to Leave → Apply.
2. Observe the Apply Leave page.
3. Check the available leave types and application fields.

**Expected Result:** Apply Leave page should be displayed with the available leave types and required fields.

**Actual Result:** Apply Leave page was displayed with the available leave types and application fields.

**Status:** PASS

**Evidence:** [View Screenshot](../13_Evidence/Leave/TC-LEAVE-001_Apply_Leave_Page_Admin.png)

---

### TC-LEAVE-002: Verify Admin Can Apply for Own Leave

**Requirement ID:** `FR-LEAVE-003`
**Scenario ID:** `TS-LEAVE-002`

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

**Actual Result:** Admin was able to submit a leave application successfully.

**Status:** PASS

---

### TC-LEAVE-003: Verify Admin My Leave Page

**Requirement ID:** `FR-LEAVE-009`
**Scenario ID:** `TS-LEAVE-003`

**Login as:** Admin

**Navigation:** Leave → My Leave

**Preconditions:** Admin account is logged in.

**Steps:**
1. Navigate to Leave → My Leave.
2. Observe the available filters and leave records.

**Expected Result:** My Leave page should display the logged-in Admin's leave records.

**Actual Result:** Admin's My Leave page displayed the available leave records and filters as expected.

**Status:** PASS

---

### TC-LEAVE-004: Verify Admin Leave Application Status

**Requirement ID:** `FR-LEAVE-010`
**Scenario ID:** `TS-LEAVE-004`

**Login as:** Admin

**Navigation:** Leave → My Leave

**Preconditions:** Admin has submitted a leave application.

**Steps:**
1. Navigate to Leave → My Leave.
2. Search for the submitted leave application.
3. Observe its status.

**Expected Result:** The submitted leave application and its current status should be displayed.

**Actual Result:** Submitted leave application and its status were displayed correctly.

**Status:** PASS

---

## Admin – Entitlements

### TC-LEAVE-005: Verify Adding Leave Entitlement for an Employee

**Requirement ID:** `FR-LEAVE-016`
**Scenario ID:** `TS-LEAVE-005`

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

**Actual Result:** Leave entitlement was added successfully for the selected employee.

**Status:** PASS

**Evidence:** [View Screenshot](../13_Evidence/Leave/TC-LEAVE-005_Add_Leave_Entitlement.png)
---

### TC-LEAVE-006: Verify Employee Entitlements Page

**Requirement ID:** `FR-LEAVE-017`
**Scenario ID:** `TS-LEAVE-006`

**Login as:** Admin

**Navigation:** Leave → Entitlements → Employee

**Preconditions:** Leave entitlement exists for an employee.

**Steps:**
1. Navigate to Leave → Entitlements → Employee.
2. Enter the employee details.
3. Click Search.
4. Observe the entitlement records.

**Expected Result:** Entitlement records for the selected employee should be displayed correctly.

**Actual Result:** Entitlement records for the selected employee were displayed correctly.

**Status:** PASS

---

### TC-LEAVE-007: Verify Admin My Entitlements Page

**Requirement ID:** `FR-LEAVE-018`
**Scenario ID:** `TS-LEAVE-007`

**Login as:** Admin

**Navigation:** Leave → Entitlements → My Entitlements

**Preconditions:** Admin has a leave entitlement.

**Steps:**
1. Navigate to Leave → Entitlements → My Entitlements.
2. Observe the entitlement details.

**Expected Result:** Entitlement details for the logged-in Admin should be displayed.

**Actual Result:** Admin's leave entitlement details were displayed correctly.

**Status:** PASS

---

## Admin – Reports

### TC-LEAVE-008: Verify Leave Entitlements and Usage Report

**Requirement ID:** `FR-LEAVE-019`
**Scenario ID:** `TS-LEAVE-008`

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

**Actual Result:** Leave entitlement and usage report was generated and displayed as expected.

**Status:** PASS

---

### TC-LEAVE-009: Verify My Leave Entitlements and Usage Report as Admin

**Requirement ID:** `FR-LEAVE-020`
**Scenario ID:** `TS-LEAVE-009`

**Login as:** Admin

**Navigation:** Leave → Reports → My Leave Entitlements and Usage Report

**Preconditions:** Admin has leave entitlement or usage records.

**Steps:**
1. Navigate to Leave → Reports → My Leave Entitlements and Usage Report.
2. Generate the report.
3. Observe the displayed details.

**Expected Result:** Report should display the logged-in Admin's leave entitlement and usage details.

**Actual Result:** Admin's leave entitlement and usage report was displayed correctly.

**Status:** PASS

---

## Admin – Configure

### TC-LEAVE-010: Verify Leave Period Configuration

**Requirement ID:** `FR-LEAVE-021`
**Scenario ID:** `TS-LEAVE-010`

**Login as:** Admin

**Navigation:** Leave → Configure → Leave Period

**Steps:**
1. Navigate to Leave → Configure → Leave Period.
2. Observe the current leave period settings.
3. Verify the available configuration options.

**Expected Result:** Leave period configuration should be displayed correctly.

**Actual Result:** Leave period configuration and available options were displayed as expected.

**Status:** PASS

---

### TC-LEAVE-011: Verify Leave Types Configuration

**Requirement ID:** `FR-LEAVE-022`
**Scenario ID:** `TS-LEAVE-011`

**Login as:** Admin

**Navigation:** Leave → Configure → Leave Types

**Steps:**
1. Navigate to Leave → Configure → Leave Types.
2. Observe the available leave types.
3. Verify the available actions for managing leave types.

**Expected Result:** Configured leave types should be displayed with the available management actions.

**Actual Result:** Configured leave types and available management actions were displayed as expected.

**Status:** PASS

---

### TC-LEAVE-012: Verify Work Week Configuration

**Requirement ID:** `FR-LEAVE-023`
**Scenario ID:** `TS-LEAVE-012`

**Login as:** Admin

**Navigation:** Leave → Configure → Work Week

**Steps:**
1. Navigate to Leave → Configure → Work Week.
2. Observe the configured working days.
3. Verify the available configuration options.

**Expected Result:** Work week settings should be displayed correctly.

**Actual Result:** Work week settings and available configuration options were displayed as expected.

**Status:** PASS

---

### TC-LEAVE-013: Verify Holidays Configuration

**Requirement ID:** `FR-LEAVE-024`
**Scenario ID:** `TS-LEAVE-013`

**Login as:** Admin

**Navigation:** Leave → Configure → Holidays

**Steps:**
1. Navigate to Leave → Configure → Holidays.
2. Observe the configured holidays.
3. Verify the available actions for managing holidays.

**Expected Result:** Configured holidays should be displayed correctly.

**Actual Result:** Configured holidays and available management actions were displayed as expected.

**Status:** PASS

---

## Admin – Leave List and Assign Leave

### TC-LEAVE-014: Verify Leave List Page as Admin

**Requirement ID:** `FR-LEAVE-002`
**Scenario ID:** `TS-LEAVE-014`

**Login as:** Admin

**Navigation:** Leave → Leave List

**Preconditions:** Admin account has access to Leave List.

**Steps:**
1. Navigate to Leave → Leave List.
2. Observe the available filters and leave records.

**Expected Result:** Leave List page should display available filters and employee leave records.

**Actual Result:** Leave List page displayed the available filters and employee leave records as expected.

**Status:** PASS

---

### TC-LEAVE-015: Verify Search Using Leave List Filters

**Requirement ID:** `FR-LEAVE-008`
**Scenario ID:** `TS-LEAVE-015`

**Login as:** Admin

**Navigation:** Leave → Leave List

**Preconditions:** Leave records exist.

**Steps:**
1. Navigate to Leave → Leave List.
2. Enter employee details or other available search criteria.
3. Click Search.
4. Observe the results.

**Expected Result:** Leave records matching the selected criteria should be displayed.

**Actual Result:** Leave records matching the selected search criteria were displayed correctly.

**Status:** PASS

---

### TC-LEAVE-016: Verify Approval of Employee Leave Application

**Requirement ID:** `FR-LEAVE-011`
**Scenario ID:** `TS-LEAVE-016`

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

**Actual Result:** Employee leave application was approved successfully and the status was updated.

**Status:** PASS

**Evidence:** [View Screenshot](../13_Evidence/Leave/TC-LEAVE-016_Approve_Leave.png)

---

### TC-LEAVE-017: Verify Rejection of Employee Leave Application

**Requirement ID:** `FR-LEAVE-012`
**Scenario ID:** `TS-LEAVE-017`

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

**Actual Result:** Employee leave application was rejected successfully and the status was updated.

**Status:** PASS

---

### TC-LEAVE-018: Verify Assign Leave Functionality

**Requirement ID:** `FR-LEAVE-025`
**Scenario ID:** `TS-LEAVE-018`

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

**Actual Result:** Leave was assigned successfully to the selected employee.

**Status:** PASS

**Evidence:** [View Screenshot](../13_Evidence/Leave/TC-LEAVE-018_Assign_Leave.png)

---

# B. Employee Test Cases

## Employee – Apply and My Leave

### TC-LEAVE-019: Verify Apply Leave Page as Employee

**Requirement ID:** `FR-LEAVE-001`
**Scenario ID:** `TS-LEAVE-019`

**Login as:** Employee

**Navigation:** Leave → Apply

**Preconditions:** Employee account is available.

**Steps:**
1. Log in using the employee account.
2. Navigate to Leave → Apply.
3. Observe the available leave types and application fields.

**Expected Result:** Apply Leave page should be displayed with the available leave types and application fields.

**Actual Result:** Apply Leave page was displayed with the available leave types and application fields.

**Status:** PASS

---

### TC-LEAVE-020: Verify Applying for Leave with Valid Details

**Requirement ID:** `FR-LEAVE-003`
**Scenario ID:** `TS-LEAVE-020`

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

**Actual Result:** Employee was able to submit a leave application successfully.

**Status:** PASS

**Evidence:** [View Screenshot](../13_Evidence/Leave/TC-LEAVE-020_Apply_Leave_Employee.png)

---

### TC-LEAVE-021: Verify Mandatory Field Validation During Leave Application

**Requirement ID:** `FR-LEAVE-004`
**Scenario ID:** `TS-LEAVE-021`

**Login as:** Employee

**Navigation:** Leave → Apply

**Steps:**
1. Navigate to Leave → Apply.
2. Leave the required fields empty.
3. Click Apply.
4. Observe the validation messages.

**Expected Result:** Leave application should not be submitted and required field validations should be displayed.

**Actual Result:** Leave application was not submitted and required field validations were displayed as expected.

**Status:** PASS

---

### TC-LEAVE-022: Verify Leave Application Without Selecting Leave Type

**Requirement ID:** `FR-LEAVE-005`
**Scenario ID:** `TS-LEAVE-022`

**Login as:** Employee

**Navigation:** Leave → Apply

**Steps:**
1. Navigate to Leave → Apply.
2. Leave Leave Type unselected.
3. Enter valid dates.
4. Click Apply.
5. Observe the validation message.

**Expected Result:** Leave application should not be submitted without selecting a leave type.

**Actual Result:** Leave application was not submitted and the leave type validation was displayed as expected.

**Status:** PASS

---

### TC-LEAVE-023: Verify Leave Application with Invalid Date Range

**Requirement ID:** `FR-LEAVE-006`
**Scenario ID:** `TS-LEAVE-023`

**Login as:** Employee

**Navigation:** Leave → Apply

**Steps:**
1. Navigate to Leave → Apply.
2. Select a leave type.
3. Enter a From Date later than the To Date.
4. Click Apply.
5. Observe the validation message.

**Expected Result:** Invalid date range should not be accepted.

**Actual Result:** Invalid date range was not accepted and validation was displayed as expected.

**Status:** PASS

**Evidence:** [View Screenshot](../13_Evidence/Leave/TC-LEAVE-023_Invalid_Date_Validation.png)

---

### TC-LEAVE-024: Verify Leave Application Exceeding Available Balance

**Requirement ID:** `FR-LEAVE-007`, `FR-LEAVE-014`
**Scenario ID:** `TS-LEAVE-024`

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

**Actual Result:** The leave application was handled according to the configured balance rules. This test did not directly verify the available balance displayed on the page. The PASS status applies to the observed application handling only; the available-balance display requirement (FR-LEAVE-014) remains partially covered and requires separate verification.

**Status:** PASS

---

### TC-LEAVE-025: Verify My Leave Page as Employee

**Requirement ID:** `FR-LEAVE-009`
**Scenario ID:** `TS-LEAVE-025`

**Login as:** Employee

**Navigation:** Leave → My Leave

**Steps:**
1. Navigate to Leave → My Leave.
2. Observe the available filters and leave records.

**Expected Result:** Employee should be able to view their own leave records.

**Actual Result:** Employee was able to view their own leave records as expected.

**Status:** PASS

---

### TC-LEAVE-026: Verify Submitted Leave Application Status

**Requirement ID:** `FR-LEAVE-010`
**Scenario ID:** `TS-LEAVE-026`

**Login as:** Employee

**Navigation:** Leave → My Leave

**Preconditions:** Employee has submitted a leave application.

**Steps:**
1. Navigate to Leave → My Leave.
2. Search for the submitted application.
3. Observe its status.

**Expected Result:** Submitted leave application and its current status should be displayed correctly.

**Actual Result:** Submitted leave application and its current status were displayed correctly.

**Status:** PASS

---

### TC-LEAVE-027: Verify Leave Cancellation Where Available

**Requirement ID:** `FR-LEAVE-013`
**Scenario ID:** `TS-LEAVE-027`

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

**Actual Result:** Leave application was cancelled successfully and the updated status was displayed.

**Status:** PASS

---

## Employee – Entitlements and Reports

### TC-LEAVE-028: Verify My Entitlements Page as Employee

**Requirement ID:** `FR-LEAVE-018`
**Scenario ID:** `TS-LEAVE-028`

**Login as:** Employee

**Navigation:** Leave → Entitlements → My Entitlements

**Preconditions:** Leave entitlement has been added for the employee.

**Steps:**
1. Navigate to Leave → Entitlements → My Entitlements.
2. Observe the entitlement details.
3. Verify the leave type and entitlement amount.

**Expected Result:** Employee should be able to view their own leave entitlement details.

**Actual Result:** Employee's leave entitlement details were displayed correctly.

**Status:** PASS

---

### TC-LEAVE-029: Verify My Leave Entitlements and Usage Report as Employee

**Requirement ID:** `FR-LEAVE-020`
**Scenario ID:** `TS-LEAVE-029`

**Login as:** Employee

**Navigation:** Leave → Reports → My Leave Entitlements and Usage Report

**Preconditions:** Employee has leave entitlement or usage records.

**Steps:**
1. Navigate to Leave → Reports → My Leave Entitlements and Usage Report.
2. Generate the report.
3. Observe the displayed details.

**Expected Result:** Report should display the logged-in employee's leave entitlement and usage details.

**Actual Result:** Employee's leave entitlement and usage report was displayed correctly.

**Status:** PASS

---

### TC-LEAVE-030: Verify Employee Cannot Access Another Employee's Leave Records

**Requirement ID:** `FR-LEAVE-015`
**Scenario ID:** `TS-LEAVE-030`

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

**Actual Result:** After logging in as Employee A, the My Leave page displayed Employee A's leave records only. Employee B's leave records were not available under Employee A's account.

**Status:** PASS

---

# Execution Summary

| Metric | Result |
|---|---:|
| Total Test Cases | 30 |
| Passed | 30 |
| Failed | 0 |
| Blocked | 0 |
| Not Run | 0 |
| **Pass Percentage** | **100%** |

## Role-wise Execution Summary

| Role | Total | Passed | Failed |
|---|---:|---:|---:|
| Admin | 18 | 18 | 0 |
| Employee | 12 | 12 | 0 |
| **Total** | **30** | **30** | **0** |

**Overall Result:** All 30 Leave module test cases passed.

**Note:** Test cases were executed using the Admin account and created Employee account. Results reflect the tested OrangeHRM environment.