# Admin – Test Scenarios

## Module Overview

The Admin module provides administrative functionality for managing application users, user roles, and access permissions.

## Test Scenarios

| Scenario ID | Requirement ID | Test Scenario | Expected Result |
|---|---|---|---|
| TS-ADMIN-001 | FR-ADMIN-001 | Verify that the Admin module is accessible to an authorized user | Admin module should be displayed |
| TS-ADMIN-002 | FR-ADMIN-002 | Verify the System Users page | User list and available search fields should be displayed |
| TS-ADMIN-003 | FR-ADMIN-002 | Verify the user list displays existing users | Available user records should be displayed |
| TS-ADMIN-004 | FR-ADMIN-003 | Verify user search using a valid username | Matching user record should be displayed |
| TS-ADMIN-005 | FR-ADMIN-003 | Verify user search using an invalid username | No matching user record should be displayed |
| TS-ADMIN-006 | FR-ADMIN-004 | Verify user search using available user role filters | Users matching the selected role should be displayed |
| TS-ADMIN-007 | FR-ADMIN-004 | Verify user search using available status filters | Users matching the selected status should be displayed |
| TS-ADMIN-008 | FR-ADMIN-005 | Verify adding a user with valid details | User should be created successfully |
| TS-ADMIN-009 | FR-ADMIN-006 | Verify mandatory field validations while adding a user | Required field validations should be displayed and user creation should be prevented |
| TS-ADMIN-010 | FR-ADMIN-007 | Verify user creation with an already existing username | Duplicate username should not be accepted |
| TS-ADMIN-011 | FR-ADMIN-008 | Verify available user roles during user creation | Available user roles should be displayed |
| TS-ADMIN-012 | FR-ADMIN-008 | Verify user status selection during user creation | User should be saved with the selected status |
| TS-ADMIN-013 | FR-ADMIN-009 | Verify user details after creation | Saved user details should be displayed correctly |
| TS-ADMIN-014 | FR-ADMIN-010 | Verify updating an existing user | Updated user information should be saved and displayed correctly |
| TS-ADMIN-015 | FR-ADMIN-011 | Verify reset functionality on the user search form | Search fields should be cleared or restored to their default values |
| TS-ADMIN-016 | FR-ADMIN-012 | Verify pagination in the user list | User list should navigate between available pages |
| TS-ADMIN-017 | FR-ADMIN-013 | Verify Admin module access for a user without required permissions | Admin functionality should not be accessible to a user without the required permissions |
| TS-ADMIN-018 | FR-ADMIN-014 | Verify changing an existing user's status | Selected user status should be updated successfully and displayed correctly |

## Scenario Coverage

The scenarios cover Admin module access, user listing, search, user creation, field validation, duplicate username validation, role and status selection, user updates, search reset, pagination, and permission restrictions.

Detailed test cases are maintained in `05_Test_Cases/Admin_Test_Cases.md`.