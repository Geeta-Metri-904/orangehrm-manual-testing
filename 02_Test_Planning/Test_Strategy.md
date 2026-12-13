# Test Strategy – OrangeHRM

## 1. Introduction

This document describes the testing strategy followed for the OrangeHRM manual testing project.

The strategy covers the testing types, module-wise approach, test design techniques, execution process, and defect reporting followed during the project.

## 2. Testing Types

The following testing types were included:

| Testing Type | Description |
|---|---|
| Functional Testing | Verified that application features worked according to expected behavior |
| Positive Testing | Verified functionality using valid inputs |
| Negative Testing | Checked behavior using invalid or missing inputs |
| UI Testing | Checked page elements, labels, buttons, fields, and navigation |
| End-to-End Testing | Validated complete user workflows across the application |
| Exploratory Testing | Performed on the Login module; four observations were documented |
| Regression Testing | Re-tested important workflows to identify unexpected behavior |

## 3. Module-wise Testing Strategy

Exploratory testing was documented for Login only. The module-wise activities below describe the functional test approach; they do not imply separate exploratory sessions for every module.

### Login

- Verified login with valid credentials.
- Checked login behavior with invalid credentials.
- Verified mandatory field validations.
- Tested logout functionality.
- Checked navigation after successful login.
- Checked browser navigation after logout.

### PIM

- Verified employee listing and employee details.
- Created employees using valid and invalid inputs.
- Checked mandatory field validations.
- Searched employees using name and employee ID.
- Updated employee information.
- Verified whether updated information was retained.
- Checked pagination and available employee actions.
- Evaluated access restrictions where suitable test accounts were available.

### Admin

- Verified user listing and search functionality.
- Created users with valid details.
- Checked mandatory field validations.
- Verified available user roles and statuses.
- Tested user details and update functionality.
- Checked available role-related functionality.

### Leave

- Verified leave application functionality.
- Checked leave type and date selection.
- Verified leave list and application status.
- Checked leave approval or rejection workflows where access was available.
- Verified leave balance information where applicable.

### Recruitment

- Verified candidate listing and search.
- Added candidates with valid details.
- Checked mandatory field validations.
- Verified candidate details and updates.
- Checked recruitment status changes and available actions.

## 4. Test Design Techniques

The following techniques are reflected in the documented test cases:

| Technique | How it was applied | Example Test Cases |
|---|---|---|
| Equivalence Partitioning | Used valid and invalid input categories for login, search, and candidate email validation. | TC-LOGIN-003, TC-LOGIN-004, TC-LOGIN-005, TC-ADMIN-005, TC-REC-009 |
| State Transition Testing | Verified behavior when leave applications or candidate records changed status. | TC-LEAVE-016, TC-LEAVE-017, TC-LEAVE-027, TC-REC-014 |
| Use Case Testing | Validated end-to-end user workflows across key modules. | TC-LOGIN-002, TC-LOGIN-012, TC-LEAVE-020, TC-REC-007 |

Boundary Value Analysis, Decision Table Testing, and Error Guessing are not listed as completed techniques because the current test case documentation does not clearly demonstrate their application.

## 5. Test Execution Approach

The following execution process was followed:

1. Reviewed the application functionality.
2. Prepared test scenarios for the selected modules.
3. Created detailed test cases with preconditions, steps, and expected results.
4. Prepared synthetic test data.
5. Executed test cases against the application.
6. Recorded actual results and execution status.
7. Captured screenshots for relevant execution results.
8. Documented reproducible issues.
9. Recorded blocked and further-verification cases.
10. Performed regression testing on selected workflows.

## 6. Defect Management Strategy

Issues identified during testing were documented with clear reproduction steps and supporting evidence.

- **Severity** indicated the impact of the issue on application functionality.
- **Priority** indicated how urgently the issue should be addressed.
- **Defect Status** represented the issue's tracking state.

Issues were documented only when there was a clear observation or sufficient supporting information.

Cases that could not be completed because of access limitations were marked as BLOCKED. Cases requiring additional validation were marked as NEEDS FURTHER VERIFICATION.

## 7. Regression Testing Strategy

Regression testing focused on important application workflows, including:

- Login and logout
- Employee creation and update
- Employee search
- User management
- Leave application and status updates
- Candidate creation and updates

The regression suite is maintained in `10_Regression_Testing/Regression_Suite.md`.

## 8. Test Completion

Project completion was evaluated based on:

- Planned test coverage
- Test execution results
- Issues identified
- Blocked test cases
- Cases requiring further verification
- Not-run test cases
- Documented testing limitations

The final testing outcome is documented in the Test Summary Report.

## 9. Assumptions and Limitations

- Testing was performed on the publicly available OrangeHRM demo.
- Application features depended on the available demo access.
- Some role-based scenarios required additional user accounts.
- Shared demo data could change or reset.
- Application behavior could change without notice.
- Performance, security, and API testing were outside the scope of this project.