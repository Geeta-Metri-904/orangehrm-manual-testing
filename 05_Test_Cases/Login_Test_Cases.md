# Login – Detailed Test Cases

## Module Overview

The Login module allows users to access OrangeHRM using valid login credentials.

**Application URL:** https://opensource-demo.orangehrmlive.com/

## Test Cases

### TC-LOGIN-001: Verify Login Page Display

**Preconditions:** Application URL is available.

**Steps:**
1. Open the OrangeHRM application URL.
2. Observe the login page.

**Test Data:** Application URL

**Expected Result:** Login page should be displayed with Username, Password, and Login button.

**Actual Result:** Not Executed

**Status:** NOT RUN

---

### TC-LOGIN-002: Verify Login with Valid Credentials

**Preconditions:** Valid demo credentials are available.

**Steps:**
1. Open the login page.
2. Enter a valid username and password.
3. Click Login.

**Test Data:** Valid demo username and password.

**Expected Result:** User should be logged in successfully and Dashboard should be displayed.

**Actual Result:** Not Executed

**Status:** NOT RUN

---

### TC-LOGIN-003: Verify Login with Invalid Username

**Preconditions:** Login page is displayed.

**Steps:**
1. Enter an invalid username.
2. Enter a password.
3. Click Login.

**Test Data:** Username: `InvalidUser123`; Password: Invalid password.

**Expected Result:** Login should fail and an appropriate error message should be displayed.

**Actual Result:** Not Executed

**Status:** NOT RUN

---

### TC-LOGIN-004: Verify Login with Invalid Password

**Preconditions:** Login page is displayed.

**Steps:**
1. Enter a valid username.
2. Enter an invalid password.
3. Click Login.

**Test Data:** Valid demo username; Password: `InvalidPassword123`.

**Expected Result:** Login should fail and an appropriate error message should be displayed.

**Actual Result:** Not Executed

**Status:** NOT RUN

---

### TC-LOGIN-005: Verify Login with Invalid Username and Password

**Preconditions:** Login page is displayed.

**Steps:**
1. Enter an invalid username and password.
2. Click Login.

**Test Data:** Username: `InvalidUser123`; Password: `InvalidPassword123`.

**Expected Result:** Login should fail and an appropriate error message should be displayed.

**Actual Result:** Not Executed

**Status:** NOT RUN

---

### TC-LOGIN-006: Verify Mandatory Validation for Empty Username

**Preconditions:** Login page is displayed.

**Steps:**
1. Leave Username empty.
2. Enter a password.
3. Click Login.

**Test Data:** Username: Empty; Password: Valid demo password.

**Expected Result:** Login should not proceed and required field validation should be displayed for Username.

**Actual Result:** Not Executed

**Status:** NOT RUN

---

### TC-LOGIN-007: Verify Mandatory Validation for Empty Password

**Preconditions:** Login page is displayed.

**Steps:**
1. Enter a username.
2. Leave Password empty.
3. Click Login.

**Test Data:** Username: Valid demo username; Password: Empty.

**Expected Result:** Login should not proceed and required field validation should be displayed for Password.

**Actual Result:** Not Executed

**Status:** NOT RUN

---

### TC-LOGIN-008: Verify Mandatory Validation for Empty Username and Password

**Preconditions:** Login page is displayed.

**Steps:**
1. Leave both fields empty.
2. Click Login.

**Test Data:** Username: Empty; Password: Empty.

**Expected Result:** Login should not proceed and required field validations should be displayed.

**Actual Result:** Not Executed

**Status:** NOT RUN

---

### TC-LOGIN-009: Verify Password Field Masking

**Preconditions:** Login page is displayed.

**Steps:**
1. Enter a sample password in the Password field.
2. Observe the entered characters.

**Test Data:** Sample password.

**Expected Result:** Password characters should be masked.

**Actual Result:** Not Executed

**Status:** NOT RUN

---

### TC-LOGIN-010: Verify Login Using Enter Key

**Preconditions:** Valid demo credentials are available.

**Steps:**
1. Enter a valid username.
2. Enter the corresponding password.
3. Press Enter.

**Test Data:** Valid demo credentials.

**Expected Result:** Login should be triggered and the user should be logged in successfully.

**Actual Result:** Not Executed

**Status:** NOT RUN

---

### TC-LOGIN-011: Verify Forgot Password Navigation

**Preconditions:** Login page is displayed.

**Steps:**
1. Click the Forgot your password? link.
2. Observe the displayed page.

**Test Data:** Not Required.

**Expected Result:** Forgot Password page should be displayed.

**Actual Result:** Not Executed

**Status:** NOT RUN

---

### TC-LOGIN-012: Verify Logout Functionality

**Preconditions:** User is logged in successfully.

**Steps:**
1. Click the user profile menu.
2. Select Logout.
3. Observe the displayed page.

**Test Data:** Logged-in demo account.

**Expected Result:** User should be logged out and redirected to the login page.

**Actual Result:** Not Executed

**Status:** NOT RUN

---

### TC-LOGIN-013: Verify Browser Back Navigation After Logout

**Preconditions:** User has logged in and logged out successfully.

**Steps:**
1. Log in to the application.
2. Navigate to Dashboard.
3. Log out.
4. Click the browser Back button.

**Test Data:** Logged-in demo account.

**Expected Result:** Authenticated pages should not be accessible without logging in again.

**Actual Result:** Not Executed

**Status:** NOT RUN


