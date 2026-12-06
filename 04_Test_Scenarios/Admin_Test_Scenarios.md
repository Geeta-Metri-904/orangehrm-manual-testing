# Admin – Test Scenarios

## Module Overview

The Admin module provides administrative functionality for managing application users, user roles, and access permissions.

## Test Scenarios

| Scenario ID | Test Scenario | Expected Result |
|---|---|---|
| TS-ADMIN-001 | Verify that the Admin module is accessible to an authorized user | Admin module should be displayed |
| TS-ADMIN-002 | Verify the System Users page | User list and available search fields should be displayed |
| TS-ADMIN-003 | Verify the user list displays existing users | User records should be displayed |
| TS-ADMIN-004 | Verify user search using a valid username | Matching user record should be displayed |
| TS-ADMIN-005 | Verify user search using an invalid username | No matching user record should be displayed |
| TS-ADMIN-006 | Verify user search using available user role filters | Matching users should be displayed |
| TS-ADMIN-007 | Verify user search using available status filters | Matching users should be displayed |
| TS-ADMIN-008 | Verify adding a user with valid details | User should be created successfully |
| TS-ADMIN-009 | Verify mandatory field validations while adding a user | Required field validations should be displayed |
| TS-ADMIN-010 | Verify user creation with an already existing username | Duplicate username should not be accepted |
| TS-ADMIN-011 | Verify available user roles during user creation | Available roles should be displayed |
| TS-ADMIN-012 | Verify user status selection during user creation | Selected status should be saved |
| TS-ADMIN-013 | Verify user details after creation | Saved user details should be displayed correctly |
| TS-ADMIN-014 | Verify updating an existing user | Updated user information should be saved |
| TS-ADMIN-015 | Verify changing an existing user's status | User status should be updated successfully |
| TS-ADMIN-016 | Verify reset functionality on the user search form | Search fields should be cleared or restored to their default values |
| TS-ADMIN-017 | Verify pagination in the user list | User list should navigate between available pages |
| TS-ADMIN-018 | Verify Admin module access for a user without required permissions | Restricted access should be enforced |

