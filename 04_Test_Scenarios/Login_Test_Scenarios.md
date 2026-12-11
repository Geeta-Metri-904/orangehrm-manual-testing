# Login – Test Scenarios

## Module Overview

The Login module allows users to access the OrangeHRM application using valid login credentials.

## Test Scenarios

| Scenario ID | Test Scenario | Expected Result |
|---|---|---|
| TS-LOGIN-001 | Verify that the login page is displayed when accessing the application URL | Login page should be displayed with the required fields and Login button |
| TS-LOGIN-002 | Verify login using valid username and password | User should be logged in successfully and the Dashboard should be displayed |
| TS-LOGIN-003 | Verify login using an invalid username | Login should be unsuccessful and an appropriate error message should be displayed |
| TS-LOGIN-004 | Verify login using an invalid password | Login should be unsuccessful and an appropriate error message should be displayed |
| TS-LOGIN-005 | Verify login using an invalid username and password | Login should be unsuccessful and an appropriate error message should be displayed |
| TS-LOGIN-006 | Verify login with the username field left empty | Required field validation should be displayed for Username |
| TS-LOGIN-007 | Verify login with the password field left empty | Required field validation should be displayed for Password |
| TS-LOGIN-008 | Verify login with both username and password fields empty | Required field validations should be displayed for both fields |
| TS-LOGIN-009 | Verify password field masking | Entered password characters should be masked |
| TS-LOGIN-010 | Verify login using the Enter key | Login should be triggered and the user should be logged in successfully |
| TS-LOGIN-011 | Verify Forgot Password functionality | Password reset request should be processed and the appropriate confirmation message should be displayed |
| TS-LOGIN-012 | Verify logout functionality | User should be logged out and redirected to the Login page |
| TS-LOGIN-013 | Verify browser Back navigation after logout | Authenticated pages and protected content should not be accessible without logging in again |

## Scenario Coverage

The scenarios cover login page display, valid and invalid login attempts, mandatory field validation, password masking, keyboard-based login, password reset, logout, and browser navigation after logout.

Detailed test cases are maintained in `05_Test_Cases/Login_Test_Cases.md`.