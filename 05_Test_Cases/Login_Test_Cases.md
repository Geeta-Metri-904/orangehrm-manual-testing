# Login – Detailed Test Cases

**Manual execution date:** Sunday, 13 December 2026  
**Environment:** Windows, Google Chrome

## 1. Module Overview

The Login module allows users to access OrangeHRM using valid login credentials.

**Application URL:** https://opensource-demo.orangehrmlive.com/web/index.php/auth/login

**Demo Credentials:**
- Username: `Admin`
- Password: Refer to the official public demo credentials

## 2. Test Cases

### TC-LOGIN-001: Verify Login Page Display

**Requirement ID:** `FR-LOGIN-001`
**Scenario ID:** `TS-LOGIN-001`

**Preconditions:** Application URL is available.

**Steps:**
1. Open the OrangeHRM application URL.
2. Observe the login page.

**Test Data:** Application URL.

**Expected Result:** Login page should be displayed with Username, Password, and Login button.

**Actual Result:** Login page is displayed with Username, Password, and Login button.

**Status:** PASS

**Evidence:** [View Screenshot](../13_Evidence/Login/TC-LOGIN-001_Login_Page_Display.png)

---

### TC-LOGIN-002: Verify Login with Valid Credentials

**Requirement ID:** `FR-LOGIN-002`
**Scenario ID:** `TS-LOGIN-002`

**Preconditions:** Login page is displayed.

**Steps:**
1. Open the login page.
2. Enter the valid username.
3. Enter the valid password.
4. Click Login.

**Test Data:**
- Username: `Admin`
- Password: Refer to the official public demo credentials

**Expected Result:** User should be logged in successfully and the Dashboard should be displayed.

**Actual Result:** User logged in successfully, and the Dashboard page was displayed.

**Status:** PASS

**Evidence:** [View Screenshot](../13_Evidence/Login/TC-LOGIN-002_Valid_Login.png)

---

### TC-LOGIN-003: Verify Login with Invalid Username

**Requirement ID:** `FR-LOGIN-003`
**Scenario ID:** `TS-LOGIN-003`

**Preconditions:** Login page is displayed.

**Steps:**
1. Enter an invalid username.
2. Enter a password.
3. Click Login.

**Test Data:**
- Username: `InvalidUser_QA_001`
- Password: Refer to the official public demo credentials

**Expected Result:** Login should fail and an appropriate error message should be displayed.

**Actual Result:** Login was unsuccessful, and the application displayed the error message "Invalid credentials".

**Status:** PASS

**Evidence:** [View Screenshot](../13_Evidence/Login/TC-LOGIN-003_Invalid_Username.png)

---

### TC-LOGIN-004: Verify Login with Invalid Password

**Requirement ID:** `FR-LOGIN-003`
**Scenario ID:** `TS-LOGIN-004`

**Preconditions:** Login page is displayed.

**Steps:**
1. Enter a valid username.
2. Enter an invalid password.
3. Click Login.

**Test Data:**
- Username: `Admin`
- Password: `InvalidPassword123`

**Expected Result:** Login should fail and an appropriate error message should be displayed.

**Actual Result:** Login was unsuccessful, and the application displayed the error message "Invalid credentials".

**Status:** PASS

---

### TC-LOGIN-005: Verify Login with Invalid Username and Password

**Requirement ID:** `FR-LOGIN-003`
**Scenario ID:** `TS-LOGIN-005`

**Preconditions:** Login page is displayed.

**Steps:**
1. Enter an invalid username.
2. Enter an invalid password.
3. Click Login.

**Test Data:**
- Username: `InvalidUser_QA_001`
- Password: `InvalidPassword123`

**Expected Result:** Login should fail and an appropriate error message should be displayed.

**Actual Result:** Login was unsuccessful, and the application displayed the error message "Invalid credentials".

**Status:** PASS

---

### TC-LOGIN-006: Verify Mandatory Validation for Empty Username

**Requirement ID:** `FR-LOGIN-004`
**Scenario ID:** `TS-LOGIN-006`

**Preconditions:** Login page is displayed.

**Steps:**
1. Leave Username empty.
2. Enter a valid password.
3. Click Login.

**Test Data:**
- Username: Empty
- Password: Refer to the official public demo credentials

**Expected Result:** Login should not proceed and required-field validation should be displayed for Username.

**Actual Result:** Login was not successful. A required-field validation message was displayed for the Username field.

**Status:** PASS

**Evidence:** [View Screenshot](../13_Evidence/Login/TC-LOGIN-006_Empty_Username_Validation.png)

---

### TC-LOGIN-007: Verify Mandatory Validation for Empty Password

**Requirement ID:** `FR-LOGIN-004`
**Scenario ID:** `TS-LOGIN-007`

**Preconditions:** Login page is displayed.

**Steps:**
1. Enter a valid username.
2. Leave Password empty.
3. Click Login.

**Test Data:**
- Username: `Admin`
- Password: Empty

**Expected Result:** Login should not proceed and required-field validation should be displayed for Password.

**Actual Result:** Login was not successful. A required-field validation message was displayed for the Password field.

**Status:** PASS

---

### TC-LOGIN-008: Verify Mandatory Validation for Empty Username and Password

**Requirement ID:** `FR-LOGIN-004`
**Scenario ID:** `TS-LOGIN-008`

**Preconditions:** Login page is displayed.

**Steps:**
1. Leave both fields empty.
2. Click Login.

**Test Data:**
- Username: Empty
- Password: Empty

**Expected Result:** Login should not proceed and required-field validation messages should be displayed for both fields.

**Actual Result:** Login was not successful. Required-field validation messages were displayed for both Username and Password fields.

**Status:** PASS

---

### TC-LOGIN-009: Verify Password Field Masking

**Requirement ID:** `FR-LOGIN-005`
**Scenario ID:** `TS-LOGIN-009`

**Preconditions:** Login page is displayed.

**Steps:**
1. Enter a sample password in the Password field.
2. Observe the entered characters.

**Test Data:** Sample password.

**Expected Result:** Password characters should be masked.

**Actual Result:** The entered password characters were masked in the Password field.

**Status:** PASS

---

### TC-LOGIN-010: Verify Login Using Enter Key

**Requirement ID:** `FR-LOGIN-002`
**Scenario ID:** `TS-LOGIN-010`

**Preconditions:** Login page is displayed.

**Steps:**
1. Enter a valid username.
2. Enter the corresponding password.
3. Press Enter.

**Test Data:**
- Username: `Admin`
- Password: Refer to the official public demo credentials

**Expected Result:** Login should be triggered and the user should be logged in successfully.

**Actual Result:** Pressing the Enter key triggered the login process, and the user was successfully redirected to the Dashboard.

**Status:** PASS

---

### TC-LOGIN-011: Verify Forgot Password Functionality

**Requirement ID:** `FR-LOGIN-006`
**Scenario ID:** `TS-LOGIN-011`

**Preconditions:** Login page is displayed.

**Steps:**
1. Click the "Forgot your password?" link.
2. Enter the username on the Reset Password page.
3. Submit the password reset request.
4. Observe the displayed message.

**Test Data:** `TD-LOGIN-005` – Username: `Geeta` (the username entered during the original test execution). The account's existence was not confirmed.

**Expected Result:** The application should process the password reset request and display the appropriate confirmation message.

**Actual Result:** The password reset link was not sent. The application displayed the following error message:

"Your reset password link was not sent due to an error. Please contact your administrator to reset your password."

**Status:** FAIL – Observed failure in the demo environment.

**Evidence:** [View Screenshot](../13_Evidence/Login/TC-LOGIN-011_Forgot_Password_Failure.png)

---

### TC-LOGIN-012: Verify Logout Functionality

**Requirement ID:** `FR-LOGIN-007`
**Scenario ID:** `TS-LOGIN-012`

**Preconditions:** User is logged in successfully.

**Steps:**
1. Click the user profile menu.
2. Select Logout.
3. Observe the displayed page.

**Test Data:** Logged-in demo account (`Admin`).

**Expected Result:** User should be logged out and redirected to the Login page.

**Actual Result:** User was logged out successfully and redirected to the Login page.

**Status:** PASS

---

### TC-LOGIN-013: Verify Browser Back Navigation After Logout

**Requirement ID:** `FR-LOGIN-008`
**Scenario ID:** `TS-LOGIN-013`

**Preconditions:** User has logged in and logged out successfully.

**Steps:**
1. Log in to the application.
2. Navigate to the Dashboard.
3. Log out.
4. Click the browser Back button.
5. Try to access a page or perform an action.

**Test Data:** Logged-in demo account (`Admin`).

**Expected Result:** Authenticated pages and their protected content should not be accessible without logging in again.

**Actual Result:** After logout, clicking the browser Back button displayed the previously visited page. However, when attempting to access a page or perform an action, the application redirected the user to the Login page.

**Status:** NEEDS FURTHER VERIFICATION

---

## 3. Execution Summary

| Status |  Count |
|---|-------:|
| PASS |     11 |
| FAIL |      1 |
| BLOCKED |      0 |
| NEEDS FURTHER VERIFICATION |      1 |
| NOT RUN |      0 |
| **Total** | **13** |
