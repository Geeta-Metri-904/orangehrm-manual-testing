# Leave – Detailed Test Cases

## Module Overview

The Leave module supports employee leave applications and leave-related activities such as viewing leave records and managing leave statuses.

## Test Cases

### TC-LEAVE-001: Verify Leave Module Access

**Preconditions:** User is logged in with access to the Leave module.

**Steps:**
1. Log in to OrangeHRM.
2. Click the Leave menu.
3. Observe the page.

**Test Data:** Authorized demo account.

**Expected Result:** Leave module should be displayed.

**Actual Result:** Not Executed

**Status:** NOT RUN

---

### TC-LEAVE-002: Verify Leave List Page

**Preconditions:** Leave module is accessible.

**Steps:**
1. Open Leave.
2. Navigate to Leave List.
3. Observe the page.

**Test Data:** Not Required.

**Expected Result:** Leave List page should display available search filters and leave records, if any.

**Actual Result:** Not Executed

**Status:** NOT RUN

---

### TC-LEAVE-003: Verify Applying for Leave with Valid Details

**Preconditions:** User is logged in and has access to Apply Leave. A suitable leave type is available.

**Steps:**
1. Open Leave.
2. Select Apply.
3. Select a leave type.
4. Enter a valid From Date and To Date.
5. Enter comments if required.
6. Click Apply.

**Test Data:** Available leave type and valid future date range.

**Expected Result:** Leave application should be submitted successfully if the user meets the application's leave rules.

**Actual Result:** Not Executed

**Status:** NOT RUN

---

### TC-LEAVE-004: Verify Mandatory Field Validation During Leave Application

**Preconditions:** Apply Leave page is displayed.

**Steps:**
1. Leave the required fields empty.
2. Click Apply.
3. Observe the validation messages.

**Test Data:** Required fields left empty.

**Expected Result:** Leave application should not be submitted and required field validations should be displayed.

**Actual Result:** Not Executed

**Status:** NOT RUN

---

### TC-LEAVE-005: Verify Leave Application Without Selecting Leave Type

**Preconditions:** Apply Leave page is displayed.

**Steps:**
1. Leave Leave Type unselected.
2. Enter valid dates.
3. Click Apply.

**Test Data:** Valid date range; no leave type selected.

**Expected Result:** Leave application should not be submitted and leave type validation should be displayed.

**Actual Result:** Not Executed

**Status:** NOT RUN

---

### TC-LEAVE-006: Verify Leave Application with a Valid Date Range

**Preconditions:** Apply Leave page is displayed and a leave type is available.

**Steps:**
1. Select a leave type.
2. Enter a valid start date.
3. Enter an end date later than or equal to the start date.
4. Submit the application.

**Test Data:** Valid future date range.

**Expected Result:** The selected date range should be accepted if it meets the application's leave rules.

**Actual Result:** Not Executed

**Status:** NOT RUN

---

### TC-LEAVE-007: Verify Leave Application with Start Date Later Than End Date

**Preconditions:** Apply Leave page is displayed.

**Steps:**
1. Select a leave type.
2. Enter an end date earlier than the start date.
3. Submit the application.

**Test Data:** From Date later than To Date.

**Expected Result:** Invalid date range should not be accepted and appropriate validation should be displayed.

**Actual Result:** Not Executed

**Status:** NOT RUN

---

### TC-LEAVE-008: Verify Leave Application for Dates Outside Available Balance

**Preconditions:** User has a leave balance lower than the requested leave duration.

**Steps:**
1. Open Apply Leave.
2. Select a leave type with an available balance.
3. Select dates exceeding the available balance.
4. Submit the application.

**Test Data:** Requested leave duration greater than available balance.

**Expected Result:** Application should follow the configured leave balance rules and display the appropriate result or validation.

**Actual Result:** Not Executed

**Status:** NOT RUN

---

### TC-LEAVE-009: Verify Search Using Leave List Filters

**Preconditions:** Leave List page is displayed.

**Steps:**
1. Enter available search criteria.
2. Click Search.
3. Observe the results.

**Test Data:** Available employee, leave type, date, or status filters.

**Expected Result:** Leave records matching the selected search criteria should be displayed.

**Actual Result:** Not Executed

**Status:** NOT RUN

---

### TC-LEAVE-010: Verify Leave Records for a Selected Employee

**Preconditions:** Leave records are available for a known employee.

**Steps:**
1. Open Leave List.
2. Select or enter the employee details in the available filter.
3. Click Search.
4. Observe the results.

**Test Data:** Employee with an existing leave record.

**Expected Result:** Leave records for the selected employee should be displayed.

**Actual Result:** Not Executed

**Status:** NOT RUN

---

### TC-LEAVE-011: Verify Leave Application Status After Submission

**Preconditions:** A leave application has been submitted successfully.

**Steps:**
1. Open the relevant leave list or My Leave page.
2. Search for the submitted application.
3. Observe its status.

**Test Data:** Leave application created in TC-LEAVE-003.

**Expected Result:** The application should display the appropriate status based on the application's workflow.

**Actual Result:** Not Executed

**Status:** NOT RUN

---

### TC-LEAVE-012: Verify Approval of a Pending Leave Application

**Preconditions:** A pending leave application exists and the logged-in user has approval permission.

**Steps:**
1. Log in with an authorized approver account.
2. Open the Leave List.
3. Search for a pending application.
4. Select the Approve action.
5. Observe the result.

**Test Data:** Pending test leave application.

**Expected Result:** Leave application should be approved and its status should be updated accordingly.

**Actual Result:** Not Executed

**Status:** NOT RUN

---

### TC-LEAVE-013: Verify Rejection of a Pending Leave Application

**Preconditions:** A pending leave application exists and the logged-in user has approval permission.

**Steps:**
1. Log in with an authorized approver account.
2. Open the Leave List.
3. Search for a pending application.
4. Select the Reject action.
5. Observe the result.

**Test Data:** Pending test leave application.

**Expected Result:** Leave application should be rejected and its status should be updated accordingly.

**Actual Result:** Not Executed

**Status:** NOT RUN

---

### TC-LEAVE-014: Verify Leave Cancellation Where Available

**Preconditions:** A leave application exists in a status that allows cancellation.

**Steps:**
1. Open the relevant leave page.
2. Search for the test leave application.
3. Select the Cancel action if available.
4. Confirm the action if prompted.
5. Observe the updated record.

**Test Data:** Test leave application eligible for cancellation.

**Expected Result:** Leave application should be cancelled and the updated status should be displayed.

**Actual Result:** Not Executed

**Status:** NOT RUN

---

### TC-LEAVE-015: Verify Leave Balance Display

**Preconditions:** User has access to view leave balances.

**Steps:**
1. Open the Leave module.
2. Navigate to the available leave balance or entitlement view.
3. Select the relevant employee or leave type if required.
4. Observe the displayed balance.

**Test Data:** Employee with an available leave entitlement.

**Expected Result:** Leave balance information should be displayed for the selected employee and leave type.

**Actual Result:** Not Executed

**Status:** NOT RUN

---

### TC-LEAVE-016: Verify Leave Status After Approval or Rejection

**Preconditions:** A test leave application has been approved or rejected.

**Steps:**
1. Open the relevant Leave List page.
2. Search for the test application.
3. Observe the status.

**Test Data:** Application updated in TC-LEAVE-012 or TC-LEAVE-013.

**Expected Result:** The latest leave status should be displayed correctly.

**Actual Result:** Not Executed

**Status:** NOT RUN

---

### TC-LEAVE-017: Verify Leave Actions for a User Without Approval Permission

**Preconditions:** A user account without leave approval permission is available.

**Steps:**
1. Log in using the restricted account.
2. Open the Leave module.
3. Locate a pending leave application if accessible.
4. Check whether approval or rejection actions are available.

**Test Data:** Restricted user account and pending test application.

**Expected Result:** User should not be able to approve or reject leave applications without the required permission.

**Actual Result:** Not Executed

**Status:** NOT RUN

---
