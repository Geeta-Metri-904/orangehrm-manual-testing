# Admin – Detailed Test Cases

**Manual execution date:** Sunday, 13 December 2026  
**Environment:** Windows, Google Chrome

## Module Overview

The Admin module allows authorized users to manage application users, roles, and account statuses.

## Test Cases

### TC-ADMIN-001: Verify Admin Module Access

**Requirement ID:** `FR-ADMIN-001`
**Scenario ID:** `TS-ADMIN-001`

**Preconditions:** User is logged in with an account that has Admin access.

**Steps:**
1. Log in to OrangeHRM.
2. Click the Admin menu.
3. Observe the page.

**Test Data:** Authorized demo account.

**Expected Result:** Admin module should be displayed.

**Actual Result:** Admin module was displayed successfully for the authorized user.

**Status:** PASS

**Evidence:** [View Screenshot](../13_Evidence/Admin/TC-ADMIN-001_Admin_Module_Access.png)

---

### TC-ADMIN-002: Verify System Users Page

**Requirement ID:** `FR-ADMIN-002`
**Scenario ID:** `TS-ADMIN-002`

**Preconditions:** Admin module is accessible.

**Steps:**
1. Open Admin.
2. Navigate to User Management.
3. Select Users.
4. Observe the page.

**Test Data:** Not Required.

**Expected Result:** System Users page should display the available search fields and user list.

**Actual Result:** System Users page displayed the available search fields and user list.

**Status:** PASS

**Evidence:** [View Screenshot](../13_Evidence/Admin/TC-ADMIN-002_System_Users_Page.png)

---

### TC-ADMIN-003: Verify Existing User List

**Requirement ID:** `FR-ADMIN-002`
**Scenario ID:** `TS-ADMIN-003`

**Preconditions:** System Users page is displayed.

**Steps:**
1. Open the System Users page.
2. Observe the user records.

**Test Data:** Existing demo users.

**Expected Result:** Available user records should be displayed with their relevant details.

**Actual Result:** Existing user records were displayed with their relevant details.

**Status:** PASS

---

### TC-ADMIN-004: Verify User Search by Username

**Requirement ID:** `FR-ADMIN-003`
**Scenario ID:** `TS-ADMIN-004`

**Preconditions:** A known username is available in the user list.

**Steps:**
1. Enter the username in the Username search field.
2. Click Search.
3. Observe the results.

**Test Data:** Existing username from the demo.

**Expected Result:** Matching user record should be displayed.

**Actual Result:** User search by username displayed the matching record.

**Status:** PASS

**Evidence:** [View Screenshot](../13_Evidence/Admin/TC-ADMIN-004_User_Search.png)

---

### TC-ADMIN-005: Verify Search with Non-Existing Username

**Requirement ID:** `FR-ADMIN-003`
**Scenario ID:** `TS-ADMIN-005`

**Preconditions:** System Users page is displayed.

**Steps:**
1. Enter a username that does not exist.
2. Click Search.
3. Observe the results.

**Test Data:** `NoUserXYZ123`

**Expected Result:** No matching user record should be displayed.

**Actual Result:** No matching user record was displayed for the non-existing username.

**Status:** PASS

---

### TC-ADMIN-006: Verify User Search by Role

**Requirement ID:** `FR-ADMIN-004`
**Scenario ID:** `TS-ADMIN-006`

**Preconditions:** System Users page is displayed.

**Steps:**
1. Select an available user role.
2. Click Search.
3. Observe the results.

**Test Data:** An available role in the demo.

**Expected Result:** Only matching user records should be displayed.

**Actual Result:** User search by role displayed matching user records.

**Status:** PASS

---

### TC-ADMIN-007: Verify User Search by Status

**Requirement ID:** `FR-ADMIN-004`
**Scenario ID:** `TS-ADMIN-007`

**Preconditions:** System Users page is displayed.

**Steps:**
1. Select an available user status.
2. Click Search.
3. Observe the results.

**Test Data:** Enabled or Disabled, as available.

**Expected Result:** User records matching the selected status should be displayed.

**Actual Result:** User search by status displayed matching user records.

**Status:** PASS

---

### TC-ADMIN-008: Verify User Creation with Valid Details

**Requirement ID:** `FR-ADMIN-005`
**Scenario ID:** `TS-ADMIN-008`

**Preconditions:** User has permission to add application users.

**Steps:**
1. Open Admin → User Management → Users.
2. Click Add.
3. Select an available user role.
4. Select an employee if required.
5. Select the user status.
6. Enter a unique username and valid password details.
7. Save the user.

**Test Data:** Unique synthetic username and valid required details.

**Expected Result:** User should be created successfully and the saved record should be available in the user list.

**Actual Result:** User was created successfully with valid details.

**Status:** PASS

**Evidence:** [View Screenshot](../13_Evidence/Admin/TC-ADMIN-008_User_Creation.png)

---

### TC-ADMIN-009: Verify Mandatory Field Validation During User Creation

**Requirement ID:** `FR-ADMIN-006`
**Scenario ID:** `TS-ADMIN-009`

**Preconditions:** Add User page is displayed.

**Steps:**
1. Leave the mandatory fields empty.
2. Click Save.
3. Observe the validation messages.

**Test Data:** Required fields left empty.

**Expected Result:** User should not be created and required field validations should be displayed.

**Actual Result:** Required field validation messages were displayed and user creation was prevented.

**Status:** PASS

**Evidence:** [View Screenshot](../13_Evidence/Admin/TC-ADMIN-009_Mandatory_Field_Validation.png)

---

### TC-ADMIN-010: Verify Duplicate Username Validation

**Requirement ID:** `FR-ADMIN-007`
**Scenario ID:** `TS-ADMIN-010`

**Preconditions:** Add User page is displayed and an existing username is known.

**Steps:**
1. Enter the existing username.
2. Complete the other required fields with valid details.
3. Click Save.
4. Observe the result.

**Test Data:** Existing username from the demo.

**Expected Result:** Duplicate username should not be accepted and an appropriate validation message should be displayed.

**Actual Result:** Duplicate username was not accepted and an appropriate validation message was displayed.

**Status:** PASS

---

### TC-ADMIN-011: Verify User Role Options During Creation

**Requirement ID:** `FR-ADMIN-008`
**Scenario ID:** `TS-ADMIN-011`

**Preconditions:** Add User page is displayed.

**Steps:**
1. Open the User Role dropdown.
2. Observe the available options.

**Test Data:** Not Required.

**Expected Result:** Available user roles should be displayed for selection.

**Actual Result:** Available user roles were displayed in the User Role dropdown.

**Status:** PASS

---

### TC-ADMIN-012: Verify User Status Selection During Creation

**Requirement ID:** `FR-ADMIN-008`
**Scenario ID:** `TS-ADMIN-012`

**Preconditions:** Add User page is displayed.

**Steps:**
1. Open the Status dropdown.
2. Select an available status.
3. Complete the other required fields.
4. Save the user.
5. Search for the created user.

**Test Data:** Unique synthetic username and an available status.

**Expected Result:** User should be saved with the selected status.

**Actual Result:** User was saved successfully with the selected status.

**Status:** PASS

---

### TC-ADMIN-013: Verify User Details After Creation

**Requirement ID:** `FR-ADMIN-009`
**Scenario ID:** `TS-ADMIN-013`

**Preconditions:** A test user has been created successfully.

**Steps:**
1. Search for the created username.
2. Observe the displayed user details.

**Test Data:** Username created in TC-ADMIN-008.

**Expected Result:** The created user should be displayed with the saved details.

**Actual Result:** Created user was displayed with the saved details.

**Status:** PASS

---

### TC-ADMIN-014: Verify Updating an Existing User

**Requirement ID:** `FR-ADMIN-010`
**Scenario ID:** `TS-ADMIN-014`

**Preconditions:** A test user exists and the account has edit permission.

**Steps:**
1. Search for the test username.
2. Open the Edit action.
3. Update an editable field.
4. Save the changes.
5. Search for the user again.

**Test Data:** Existing test user and a valid updated value.

**Expected Result:** Updated information should be saved and displayed correctly.

**Actual Result:** Updated user information was saved and displayed correctly.

**Status:** PASS

**Evidence:** [View Screenshot](../13_Evidence/Admin/TC-ADMIN-014_Update_User.png)
---

### TC-ADMIN-015: Verify Reset Functionality on User Search

**Requirement ID:** `FR-ADMIN-011`
**Scenario ID:** `TS-ADMIN-015`

**Preconditions:** System Users page is displayed.

**Steps:**
1. Enter values in the available search fields.
2. Click Reset.
3. Observe the search fields.

**Test Data:** Any valid search values.

**Expected Result:** Search fields should be cleared or restored to their default values.

**Actual Result:** Search fields were cleared or restored to their default values after clicking Reset.

**Status:** PASS

---

### TC-ADMIN-016: Verify User List Pagination

**Requirement ID:** `FR-ADMIN-012`
**Scenario ID:** `TS-ADMIN-016`

**Preconditions:** User list contains enough records for multiple pages.

**Steps:**
1. Open the System Users page.
2. Navigate to the next page.
3. Navigate to the previous page.
4. Observe the displayed records.

**Test Data:** Existing user records.

**Expected Result:** User list should navigate between available pages correctly.

**Actual Result:** User list pagination worked correctly between available pages.

**Status:** PASS

---

### TC-ADMIN-017: Verify Admin Access for a User Without Required Permissions

**Requirement ID:** `FR-ADMIN-013`
**Scenario ID:** `TS-ADMIN-017`

**Preconditions:** A user account without Admin permissions is available.

**Steps:**
1. Log in using the restricted account.
2. Observe the available menu options.
3. Attempt to access Admin if a navigation path is available.

**Test Data:** Restricted user account.

**Expected Result:** Admin functionality should not be accessible to a user without the required permissions.

**Actual Result:** After logging in with the restricted account, the Admin module was not available to the user. Admin functionality could not be accessed through the available application navigation.

**Status:** PASS

---

### TC-ADMIN-018: Verify Changing an Existing User's Status

**Requirement ID:** `FR-ADMIN-014`
**Scenario ID:** `TS-ADMIN-018`

**Preconditions:** An existing test user is available and the logged-in account has permission to edit users.

**Steps:**
1. Open Admin → User Management → Users.
2. Search for an existing test username.
3. Click the Edit action for the user.
4. Change the user status to another available status.
5. Click Save.
6. Search for the same user again.
7. Verify the updated status.

**Test Data:** Existing test username and an available alternate status (Enabled or Disabled).

**Expected Result:** The selected user status should be updated successfully and displayed correctly in the user list.

**Actual Result:** The selected user status updated successfully and displayed correctly in the user list.

**Status:** PASS

---

## Admin Module Execution Summary

| Metric | Count |
|---|------:|
| Total Test Cases |    18 |
| Passed |    18 |
| Failed |     0 |
| Blocked |     0 |
| Not Run |     0 |
| Pass Percentage |  100% |

**Overall Result:** PASS