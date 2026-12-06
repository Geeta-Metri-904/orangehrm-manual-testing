# Login – Test Scenarios

## Module Overview

The Login module allows users to access the OrangeHRM application using valid login credentials.

## Test Scenarios

| Scenario ID | Test Scenario | Expected Result |
|---|---|---|
| TS-LOGIN-001 | Verify that the login page is displayed when accessing the application URL | Login page should be displayed |
| TS-LOGIN-002 | Verify login using valid username and password | User should be logged in successfully |
| TS-LOGIN-003 | Verify login using an invalid username | Login should be unsuccessful and an appropriate error message should be displayed |
| TS-LOGIN-004 | Verify login using an invalid password | Login should be unsuccessful and an appropriate error message should be displayed |
| TS-LOGIN-005 | Verify login using an invalid username and password | Login should be unsuccessful |
| TS-LOGIN-006 | Verify login with the username field left empty | Required field validation should be displayed |
| TS-LOGIN-007 | Verify login with the password field left empty | Required field validation should be displayed |
| TS-LOGIN-008 | Verify login with both username and password fields empty | Required field validations should be displayed |
| TS-LOGIN-009 | Verify password field masking | Password characters should be masked |
| TS-LOGIN-010 | Verify login using the Enter key | Login should be triggered when supported |
| TS-LOGIN-011 | Verify Forgot Password navigation | Forgot Password page should be displayed |
| TS-LOGIN-012 | Verify logout functionality | User should be logged out and redirected to the login page |
| TS-LOGIN-013 | Verify browser back navigation after logout | Authenticated pages should not be accessible without logging in again |

.