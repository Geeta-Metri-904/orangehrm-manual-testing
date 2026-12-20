# Recruitment – Detailed Test Cases

**Manual execution date:** Sunday, 13 December 2026  
**Environment:** Windows, Google Chrome

## Module Overview

The Recruitment module supports candidate management, including candidate creation, searching, viewing details, and managing recruitment status.

## Test Cases

### TC-REC-001: Verify Recruitment Module Access

**Requirement ID:** `FR-REC-001`
**Scenario ID:** `TS-REC-001`

**Preconditions:** User is logged in with Recruitment access.

**Steps:**
1. Log in to OrangeHRM.
2. Click the Recruitment menu.
3. Observe the page.

**Test Data:** Authorized demo account.

**Expected Result:** Recruitment module should be displayed.

**Actual Result:** Recruitment module was displayed successfully.

**Status:** PASS

**Evidence:** [View Screenshot](../13_Evidence/Recruitment/TC-REC-001_Recruitment_Module_Access.png)

---

### TC-REC-002: Verify Candidates Page

**Requirement ID:** `FR-REC-002`
**Scenario ID:** `TS-REC-002`

**Preconditions:** Recruitment module is accessible.

**Steps:**
1. Open Recruitment.
2. Navigate to Candidates.
3. Observe the page.

**Test Data:** Not Required.

**Expected Result:** Candidates page should display available search filters and candidate records.

**Actual Result:** Candidates page displayed the available search filters and candidate records.

**Status:** PASS

---

### TC-REC-003: Verify Candidate Search by Name

**Requirement ID:** `FR-REC-003`
**Scenario ID:** `TS-REC-003`

**Preconditions:** A candidate with a known name exists.

**Steps:**
1. Open the Candidates page.
2. Enter the candidate name in the available search field.
3. Click Search.
4. Observe the results.

**Test Data:** Existing candidate name.

**Expected Result:** Matching candidate record should be displayed.

**Actual Result:** Candidate search by name displayed the matching record.

**Status:** PASS

**Evidence:** [View Screenshot](../13_Evidence/Recruitment/TC-REC-003_Candidate_Search.png)

---

### TC-REC-004: Verify Candidate Search with Non-Existing Name

**Requirement ID:** `FR-REC-003`
**Scenario ID:** `TS-REC-004`

**Preconditions:** Candidates page is displayed.

**Steps:**
1. Enter a candidate name that does not exist.
2. Click Search.
3. Observe the results.

**Test Data:** `NoCandidateXYZ123`

**Expected Result:** No matching candidate record should be displayed.

**Actual Result:** No matching candidate record was displayed for the non-existing name.

**Status:** PASS

---

### TC-REC-005: Verify Candidate Search Using Vacancy Filter

**Requirement ID:** `FR-REC-004`
**Scenario ID:** `TS-REC-005`

**Preconditions:** Candidate records associated with vacancies are available.

**Steps:**
1. Open the Candidates page.
2. Select an available vacancy.
3. Click Search.
4. Observe the results.

**Test Data:** Available vacancy.

**Expected Result:** Candidate records matching the selected vacancy should be displayed.

**Actual Result:** Candidate search using the vacancy filter displayed matching records.

**Status:** PASS

---

### TC-REC-006: Verify Candidate Search Using Status Filter

**Requirement ID:** `FR-REC-004`
**Scenario ID:** `TS-REC-006`

**Preconditions:** Candidate records with different statuses are available.

**Steps:**
1. Open the Candidates page.
2. Select an available candidate status.
3. Click Search.
4. Observe the results.

**Test Data:** Available candidate status.

**Expected Result:** Candidate records matching the selected status should be displayed.

**Actual Result:** Candidate search using the status filter displayed matching records.

**Status:** PASS

---

### TC-REC-007: Verify Candidate Creation with Valid Details

**Requirement ID:** `FR-REC-005`
**Scenario ID:** `TS-REC-007`

**Preconditions:** User has permission to add candidates.

**Steps:**
1. Open Recruitment.
2. Navigate to Candidates.
3. Click Add.
4. Enter valid candidate details.
5. Complete the required fields.
6. Click Save.

**Test Data:** Synthetic candidate name, email, and other required details.

**Expected Result:** Candidate should be created successfully and the saved candidate details should be available.

**Actual Result:** Candidate was created successfully with valid details.

**Status:** PASS

**Evidence:** [View Screenshot](../13_Evidence/Recruitment/TC-REC-007_Add_Candidate.png)

---

### TC-REC-008: Verify Mandatory Field Validation During Candidate Creation

**Requirement ID:** `FR-REC-006`
**Scenario ID:** `TS-REC-008`

**Preconditions:** Add Candidate page is displayed.

**Steps:**
1. Leave the mandatory fields empty.
2. Click Save.
3. Observe the validation messages.

**Test Data:** Required fields left empty.

**Expected Result:** Candidate should not be created and required field validations should be displayed.

**Actual Result:** Required field validation messages were displayed and candidate creation was prevented.

**Status:** PASS

**Evidence:** [View Screenshot](../13_Evidence/Recruitment/TC-REC-008_Mandatory_Field_Validation.png)

---

### TC-REC-009: Verify Candidate Creation with Invalid Email Address

**Requirement ID:** `FR-REC-007`
**Scenario ID:** `TS-REC-009`

**Preconditions:** Add Candidate page is displayed.

**Steps:**
1. Enter candidate details.
2. Enter an invalid email address in the Email field.
3. Complete other required fields.
4. Click Save.

**Test Data:** `candidate@invalid`

**Expected Result:** Invalid email should be rejected with appropriate validation if email format validation is enforced.

**Actual Result:** The application displayed the email format validation message, `Expected format: admin@example.com`, for the invalid email address.

**Status:** PASS

---

### TC-REC-010: Verify Candidate Creation with Invalid Contact Number

**Requirement ID:** `FR-REC-008`
**Scenario ID:** `TS-REC-010`

**Preconditions:** Add Candidate page is displayed.

**Steps:**
1. Enter candidate details.
2. Enter an invalid contact number.
3. Complete other required fields.
4. Click Save.

**Test Data:** Invalid contact number.

**Expected Result:** Invalid contact number should be rejected if the application enforces contact number validation.

**Actual Result:** The application displayed contact number validation for the invalid contact number, and the candidate was not saved.

**Status:** PASS

---

### TC-REC-011: Verify Resume Upload During Candidate Creation

**Requirement ID:** `FR-REC-009`
**Scenario ID:** `TS-REC-011`

**Preconditions:** Add Candidate page is displayed and a supported test document is available.

**Steps:**
1. Enter candidate details.
2. Select a valid resume file.
3. Upload the file.
4. Save the candidate.
5. Observe the saved candidate record.

**Test Data:** Synthetic resume document in a supported format and size.

**Expected Result:** Resume should be uploaded successfully and associated with the candidate record.

**Actual Result:** Resume was uploaded successfully and associated with the candidate record.

**Status:** PASS

**Evidence:** [View Screenshot](../13_Evidence/Recruitment/TC-REC-011_Resume_Upload.png)

---

### TC-REC-012: Verify Candidate Details After Creation

**Requirement ID:** `FR-REC-010`
**Scenario ID:** `TS-REC-012`

**Preconditions:** A test candidate has been created successfully.

**Steps:**
1. Search for the created candidate.
2. Open the candidate record.
3. Observe the candidate details.

**Test Data:** Candidate created in TC-REC-007.

**Expected Result:** Saved candidate information should be displayed correctly.

**Actual Result:** Saved candidate information was displayed correctly.

**Status:** PASS

---

### TC-REC-013: Verify Updating Candidate Information

**Requirement ID:** `FR-REC-011`
**Scenario ID:** `TS-REC-013`

**Preconditions:** A test candidate exists and the user has edit permission.

**Steps:**
1. Search for the test candidate.
2. Open the candidate record.
3. Update an editable field.
4. Save the changes.
5. Reopen the candidate record.

**Test Data:** Existing test candidate and a valid updated value.

**Expected Result:** Updated candidate information should be saved and displayed correctly.

**Actual Result:** Updated candidate information was saved and displayed correctly.

**Status:** PASS

---

### TC-REC-014: Verify Candidate Status Change

**Requirement ID:** `FR-REC-012`
**Scenario ID:** `TS-REC-014`

**Preconditions:** A test candidate exists and the required recruitment action is available.

**Steps:**
1. Search for the test candidate.
2. Open the candidate record.
3. Select an available recruitment action.
4. Complete the required details.
5. Save the action.
6. Observe the candidate status.

**Test Data:** Test candidate and available recruitment action.

**Expected Result:** Candidate status should be updated according to the selected recruitment action.

**Actual Result:** Candidate status was updated successfully according to the selected recruitment action.

**Status:** PASS

**Evidence:** [View Screenshot](../13_Evidence/Recruitment/TC-REC-014_Candidate_Status_Change.png)

---

### TC-REC-015: Verify Adding Notes to Candidate Record

**Requirement ID:** `FR-REC-013`
**Scenario ID:** `TS-REC-015`

**Preconditions:** A candidate record exists and notes functionality is available.

**Steps:**
1. Open the test candidate record.
2. Navigate to the Notes section.
3. Enter a sample note.
4. Save the note.
5. Observe the saved note.

**Test Data:** `Candidate discussion completed for testing.`

**Expected Result:** Note should be saved and displayed in the candidate record.

**Actual Result:** Note was saved successfully and displayed in the candidate record.

**Status:** PASS

---

### TC-REC-016: Verify Candidate Status in Candidate List After Update

**Requirement ID:** `FR-REC-014`
**Scenario ID:** `TS-REC-016`

**Preconditions:** A test candidate's status has been updated successfully.

**Steps:**
1. Navigate to the Candidates page.
2. Search for the test candidate.
3. Observe the status displayed in the list.

**Test Data:** Candidate updated in TC-REC-014.

**Expected Result:** Candidate list should display the updated status.

**Actual Result:** Candidate list displayed the updated status.

**Status:** PASS

---

### TC-REC-017: Verify Available Candidate Actions

**Requirement ID:** `FR-REC-016`
**Scenario ID:** `TS-REC-017`

**Preconditions:** A test candidate record exists.

**Steps:**
1. Open the Candidates page.
2. Search for the test candidate.
3. Observe the available actions.
4. Open the candidate record and review the available actions.

**Test Data:** Existing test candidate.

**Expected Result:** Available candidate actions should be displayed based on the user's permissions and candidate status.

**Actual Result:** Available candidate actions were displayed based on the user's permissions and candidate status.

**Status:** PASS

---

### TC-REC-018: Verify Candidate List Pagination

**Requirement ID:** `FR-REC-015`
**Scenario ID:** `TS-REC-018`

**Preconditions:** Candidate list contains enough records for multiple pages.

**Steps:**
1. Open the Candidates page.
2. Navigate to the next page.
3. Navigate to the previous page.
4. Observe the displayed records.

**Test Data:** Existing candidate records.

**Expected Result:** Candidate list should navigate between available pages correctly.

**Actual Result:** Candidate list pagination worked correctly between available pages.

**Status:** PASS

---

## Recruitment Module Execution Summary

| Metric | Count |
|---|---:|
| Total Test Cases | 18 |
| Passed | 18 |
| Failed | 0 |
| Blocked | 0 |
| Not Run | 0 |
| Pass Percentage | 100% |

**Overall Result:** PASS