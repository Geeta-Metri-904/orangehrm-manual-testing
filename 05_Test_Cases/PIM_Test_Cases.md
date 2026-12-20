# PIM – Detailed Test Cases

**Manual execution date:** Sunday, 13 December 2026  
**Environment:** Windows, Google Chrome

## Test Case 1

**Test Case ID:** TC_PIM_001  
**Requirement ID:** FR-PIM-001  
**Scenario ID:** TS-PIM-001  
**Title:** Verify Employee List is displayed  
**Priority:** High  
**Type:** Functional

**Preconditions:**
- User is logged in.
- User has access to PIM.

**Test Steps:**
1. Navigate to PIM.
2. Open Employee List.
3. Observe the employee list page.

**Expected Result:**
- Employee List page should be displayed successfully.
- Employee records should be displayed when records are available.
- Employee Name, Employee ID and other available search fields should be visible.
- Search, Reset and available list controls should be displayed.

**Actual Result:** Employee List page was displayed successfully, and the employee list was accessible.
**Status:** PASS
**Evidence:** [View Screenshot](../13_Evidence/PIM/TC_PIM_001_Employee_List.png)

---

## Test Case 2

**Test Case ID:** TC_PIM_002  
**Requirement ID:** FR-PIM-002  
**Scenario ID:** TS-PIM-002  
**Title:** Verify employee creation with valid details  
**Priority:** High  
**Type:** Positive

**Preconditions:**
- User is logged in.
- User has permission to add employees.
- Add Employee form is accessible.

**Test Data:**
- First Name: Geeta
- Middle Name: QA
- Last Name: Tester
- Employee ID: Use a unique ID if manual entry is supported.

**Test Steps:**
1. Navigate to PIM.
2. Open Add Employee.
3. Enter the test employee details.
4. Click Save.
5. Observe the application response.

**Expected Result:**
- Employee should be created successfully.
- Appropriate success feedback should be displayed.
- The application should display the newly created employee details or profile.

**Actual Result:** Employee "Geeta QA Tester" was created successfully using valid test data. The application accepted the entered details and completed employee creation.
**Status:** PASS
**Evidence:** [View Screenshot](../13_Evidence/PIM/TC_PIM_002_Add_Employee.png)

---

## Test Case 3

**Test Case ID:** TC_PIM_003  
**Requirement ID:** FR-PIM-003  
**Scenario ID:** TS-PIM-003  
**Title:** Verify mandatory field validation during employee creation  
**Priority:** High  
**Type:** Negative

**Preconditions:**
- User is logged in.
- Add Employee form is open.

**Test Steps:**
1. Leave the First Name field empty.
2. Enter a valid Last Name.
3. Click Save.
4. Observe the validation message.
5. If possible, repeat with First Name entered and Last Name empty.

**Expected Result:**
- The application should prevent employee creation when First Name or Last Name is empty.
- Appropriate validation messages should be displayed for the missing mandatory fields.
- The employee record should not be created with incomplete details.

**Actual Result:** The application displayed validation for the missing mandatory field and prevented employee creation with incomplete details.
**Status:** PASS
**Evidence:** [View Screenshot](../13_Evidence/PIM/TC_PIM_003_Mandatory_Field_Validation.png)

---

## Test Case 4

**Test Case ID:** TC_PIM_004  
**Requirement ID:** FR-PIM-004  
**Scenario ID:** TS-PIM-004  
**Title:** Verify employee search using employee name  
**Priority:** High  
**Type:** Functional

**Preconditions:**
- User is logged in.
- At least one known employee record is available.

**Test Data:** Geeta QA Tester (employee created in TC_PIM_002).

**Test Steps:**
1. Navigate to PIM.
2. Open Employee List.
3. Enter the employee name in the supported name search field.
4. Click Search.
5. Observe the results.

**Expected Result:**
- The matching employee record should be displayed.
- The displayed employee name should match Geeta QA Tester.
- No unrelated employee records should be displayed.

**Actual Result:** Employee search using the employee name returned the matching employee record successfully.
**Status:** PASS
**Evidence:** [View Screenshot](../13_Evidence/PIM/TC_PIM_004_Search_Employee.png)

---

## Test Case 5

**Test Case ID:** TC_PIM_005  
**Requirement ID:** FR-PIM-004  
**Scenario ID:** TS-PIM-005  
**Title:** Verify employee search using employee ID  
**Priority:** High  
**Type:** Functional

**Preconditions:**
- User is logged in.
- A known employee ID is available.

**Test Data:** Employee ID assigned to Geeta QA Tester during employee creation.

**Test Steps:**
1. Navigate to PIM.
2. Open Employee List.
3. Enter the employee ID in the Employee Id search field.
4. Click Search.
5. Observe the results.

**Expected Result:**
- The matching employee record should be displayed.
- The displayed Employee ID should match the entered search value.
- The employee name should be Geeta QA Tester.

**Actual Result:** Employee search using the employee ID returned the matching employee record successfully.  
**Status:** PASS

---

## Test Case 6

**Test Case ID:** TC_PIM_006  
**Requirement ID:** FR-PIM-010  
**Scenario ID:** TS-PIM-006  
**Title:** Verify employee search when no matching record exists  
**Priority:** Medium  
**Type:** Negative

**Preconditions:**
- User is logged in.
- Employee List page is accessible.

**Test Data:** Use a search value that does not match an existing employee i.e NoRecordXYZ

**Test Steps:**
1. Navigate to PIM.
2. Open Employee List.
3. Enter a non-matching employee name.
4. Click Search.
5. Observe the results.

**Expected Result:**
- No matching employee record should be displayed.
- The application should show an appropriate no-records-found message or empty result.
- Existing employee records should not be displayed as matching results.

**Actual Result:** The application displayed an empty result for the non-matching employee search criteria and did not display unrelated employee records.
**Status:** PASS

---

## Test Case 7

**Test Case ID:** TC_PIM_007  
**Requirement ID:** FR-PIM-005  
**Scenario ID:** TS-PIM-007  
**Title:** Verify employee details are displayed  
**Priority:** High  
**Type:** Functional

**Preconditions:**
- User is logged in.
- A known employee record is available.

**Test Data:** Geeta QA Tester

**Test Steps:**
1. Navigate to PIM.
2. Search for a known employee.
3. Open the matching employee record.
4. Observe the employee details page.

**Expected Result:**
- The displayed employee name should match Geeta QA Tester.
- Employee details should belong to the selected employee.

**Actual Result:** Employee details page opened successfully and displayed the selected employee's information.  
**Status:** PASS

---

## Test Case 8

**Test Case ID:** TC_PIM_008  
**Requirement ID:** FR-PIM-006  
**Scenario ID:** TS-PIM-008  
**Title:** Verify employee information can be updated  
**Priority:** High  
**Type:** Positive

**Preconditions:**
- User is logged in.
- A test employee created by the tester is available.
- User has permission to edit employee details.

**Test Data:**
- Employee Name: Geeta QA Tester
- Field to Update: Middle Name
- Existing Value: QA
- New Value: QAUpdated

**Test Steps:**
1. Navigate to PIM.
2. Search for the test employee.
3. Open the employee details.
4. Navigate to the editable employee information section.
5. Update the selected field.
6. Click Save.
7. Observe the application response.

**Expected Result:**
- Employee information should be updated successfully.
- Appropriate success feedback should be displayed.

**Actual Result:** The Middle Name of employee Geeta QA Tester was updated from QA to QAUpdated successfully. The application displayed the updated information after saving.
**Status:** PASS
**Evidence:** [View Screenshot](../13_Evidence/PIM/TC_PIM_008_Edit_Employee.png)

---

## Test Case 9

**Test Case ID:** TC_PIM_009  
**Requirement ID:** FR-PIM-007  
**Scenario ID:** TS-PIM-009  
**Title:** Verify updated employee information is retained  
**Priority:** High  
**Type:** Functional

**Preconditions:**
- Employee Geeta QAUpdated Tester is available.
- TC_PIM_008 has been executed successfully.

**Test Steps:**
1. Navigate to PIM.
2. Search for Geeta QAUpdated Tester.
3. Open the employee details.
4. Verify the updated Middle Name.
5. Refresh the page.
6. Verify the Middle Name again.

**Expected Result:**
- The employee record should display the updated Middle Name as QAUpdated.
- The updated value should remain unchanged after reopening or refreshing the employee record.

**Actual Result:** Updated employee information was retained and displayed correctly after reopening or refreshing the employee record.  
**Status:** PASS

---

## Test Case 10

**Test Case ID:** TC_PIM_010  
**Requirement ID:** FR-PIM-009  
**Scenario ID:** TS-PIM-010  
**Title:** Verify cancel operation during employee creation  
**Priority:** Medium  
**Type:** Functional

**Preconditions:**
- User is logged in.
- Add Employee form is open.

**Test Data:**
- First Name: Geeta
- Middle Name: Cancel
- Last Name: Test

**Test Steps:**
1. Enter synthetic employee details.
2. Click Cancel instead of Save.
3. Observe the application response.
4. Navigate back to Employee List.
5. Search for the test employee if necessary.

**Expected Result:**
- Employee creation should be cancelled.
- No employee record named Geeta Cancel Test should be created.
- The application should return to the previous page or appropriate screen.

**Actual Result:** Employee creation was cancelled successfully. No new employee record was created.  
**Status:** PASS

---

## Test Case 11

**Test Case ID:** TC_PIM_011  
**Requirement ID:** FR-PIM-011  
**Scenario ID:** TS-PIM-011  
**Title:** Verify employee list pagination  
**Priority:** Medium  
**Type:** Functional

**Preconditions:**
- User is logged in.
- Employee List contains enough records to display multiple pages.

**Test Steps:**
1. Navigate to PIM.
2. Open Employee List.
3. Observe the pagination controls.
4. Navigate to the next page.
5. Observe the employee records.

**Expected Result:**
- The employee records displayed on the next page should be different from the previous page, where enough records are available.
- Pagination should not display duplicate or missing records during navigation.

**Actual Result:** Pagination worked successfully. The next page displayed different employee records, and navigating back displayed the original records.  
**Status:** PASS

---

## Test Case 12

**Test Case ID:** TC_PIM_012  
**Requirement ID:** FR-PIM-012  
**Scenario ID:** TS-PIM-012  
**Title:** Verify employee operations based on user permissions  
**Priority:** High  
**Type:** Access Control

**Preconditions:**
- A user account with restricted PIM permissions is available.
- The account can be used safely in the demo environment.

**Test Steps:**
1. Log in using the restricted user account.
2. Navigate to PIM.
3. Observe the available employee operations.
4. Attempt an operation that the user is not permitted to perform, if accessible.

**Expected Result:**
- Restricted operations should not be available to unauthorized users.
- The application should prevent unauthorized changes.

**Actual Result:** Access restriction could not be verified because a separate restricted user account was not available.
**Status:** BLOCKED

---

## Test Case 13

**Test Case ID:** TC_PIM_013  
**Requirement ID:** FR-PIM-008  
**Scenario ID:** TS-PIM-013  
**Title:** Verify employee search with invalid input  
**Priority:** Medium  
**Type:** Negative

**Preconditions:**
- User is logged in.
- Employee List page is accessible.

**Test Data:** Invalid or unsupported search input.

**Test Steps:**
1. Navigate to PIM.
2. Open Employee List.
3. Enter invalid input in an employee search field.
4. Click Search.
5. Observe the application response.

**Expected Result:**
- The application should handle invalid search input appropriately.
- It should not display unrelated employee records.
- Any applicable validation message or empty result should be displayed.

**Actual Result:** The application handled the invalid search input appropriately and did not display unrelated employee records.

**Status:** PASS

---

## PIM Execution Summary

| Metric |      Count |
|---|-----------:|
| Total Test Cases |         13 |
| Passed |         12 |
| Failed |          0 |
| Blocked |          1 |
| Not Run |          0 |
| **Execution Coverage** | **92.30%** |
| **Pass Percentage (Executed Cases)** |   **100%** |

Overall Result: 12 test cases passed and 1 test case was blocked due to the unavailability of a restricted user account.