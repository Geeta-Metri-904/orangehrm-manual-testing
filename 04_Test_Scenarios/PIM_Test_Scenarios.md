# PIM – Test Scenarios

## Module Overview

The PIM module supports employee management, including employee listing, creation, search, viewing details, updating employee information, and access control.

## Test Scenarios

| Scenario ID | Test Scenario | Requirement ID | Priority |
|---|---|---|---|
| TS-PIM-001 | Verify that the employee list is displayed | FR-PIM-001 | High |
| TS-PIM-002 | Verify that a new employee can be added with valid details | FR-PIM-002 | High |
| TS-PIM-003 | Verify mandatory field validation during employee creation | FR-PIM-003 | High |
| TS-PIM-004 | Verify employee search using employee name | FR-PIM-004 | High |
| TS-PIM-005 | Verify employee search using employee ID | FR-PIM-004 | High |
| TS-PIM-006 | Verify the application behavior when no employee matches the search criteria | FR-PIM-010 | Medium |
| TS-PIM-007 | Verify that employee details are displayed when a record is opened | FR-PIM-005 | High |
| TS-PIM-008 | Verify that employee information can be updated | FR-PIM-006 | High |
| TS-PIM-009 | Verify that updated employee information is retained after saving | FR-PIM-007 | High |
| TS-PIM-010 | Verify the cancel operation during employee creation | FR-PIM-009 | Medium |
| TS-PIM-011 | Verify employee list pagination | FR-PIM-011 | Medium |
| TS-PIM-012 | Verify access restrictions for employee operations | FR-PIM-012 | High |
| TS-PIM-013 | Verify the application behavior when invalid employee search inputs are entered | FR-PIM-008 | Medium |

## Scenario Coverage

The scenarios cover employee listing, creation, mandatory field validation, search, viewing employee details, updating information, cancellation, pagination, and access restrictions.

Individual test cases are mapped to these scenarios in `05_Test_Cases/PIM_Test_Cases.md`.