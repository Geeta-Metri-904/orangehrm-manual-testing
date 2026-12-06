# Test Plan – OrangeHRM

## 1. Project Overview

This project focuses on end-to-end manual testing of the OrangeHRM application. The objective is to validate important HR workflows, identify defects, and document testing activities using standard QA practices.

| Item | Details |
|---|---|
| Application | OrangeHRM Open Source Demo |
| Application URL | https://opensource-demo.orangehrmlive.com/ |
| Testing Type | Manual Testing |
| Testing Approach | End-to-End Testing |
| Project Status | In Progress |

## 2. Testing Objectives

- Verify that the application's major features work as expected.
- Validate important end-to-end HR workflows.
- Verify positive and negative scenarios.
- Check field validations and error messages.
- Verify data creation, update, search, and deletion where applicable.
- Identify and document reproducible defects.
- Perform regression testing on important workflows.
- Maintain test cases, test data, execution results, and traceability.

## 3. Testing Scope

### In Scope

The following modules are planned for testing:

| Module | Testing Coverage |
|---|---|
| Login | Valid login, invalid login, mandatory field validation, logout |
| PIM | Employee list, employee creation, search, employee details, update, pagination, permissions |
| Admin | User management, user creation, search, roles and permissions |
| Leave | Leave application, leave list, leave status, leave balance |
| Recruitment | Candidate creation, candidate search, candidate details, recruitment status |

Additional exploratory testing may be performed on Dashboard, Time, and My Info modules depending on application access.

### Out of Scope

- Performance and load testing
- Security penetration testing
- API testing
- Mobile application testing
- Third-party integration testing
- Production environment testing

## 4. Testing Approach

The following testing activities will be performed:

1. **Functional Testing:** Verify that application features work as expected.
2. **Positive Testing:** Verify application behavior with valid inputs.
3. **Negative Testing:** Verify application behavior with invalid, missing, or unexpected inputs.
4. **UI Testing:** Check page layouts, labels, buttons, fields, and navigation.
5. **Integration Testing:** Verify workflows involving multiple related application features.
6. **Exploratory Testing:** Explore application behavior beyond documented test cases.
7. **Regression Testing:** Re-test important functionality after changes or fixes.

## 5. Test Environment

Testing will be performed using the publicly available OrangeHRM demo application.

| Item | Details |
|---|---|
| Application | OrangeHRM Open Source Demo |
| Environment | Public Demo |
| Browser | Google Chrome |
| Operating System | Windows |
| Testing Type | Manual |
| Test Data | Synthetic test data |

Detailed environment information is maintained in `Test_Environment.md`.

## 6. Test Data

Test data will be prepared based on the functionality being tested.

Examples include:

- Valid and invalid login details
- Employee names and employee IDs
- Usernames and user roles
- Leave application details
- Candidate information
- Invalid and boundary-value inputs

Test data will be documented in `06_Test_Data/Test_Data.md`.

## 7. Entry Criteria

Testing can begin when:

- The application is accessible.
- Required login access is available.
- The functionality under test is available.
- Relevant test scenarios and test cases are prepared.
- Required test data is available.

## 8. Exit Criteria

Testing for a module can be considered complete when:

- Planned test cases have been executed or their status is documented.
- Actual results are recorded.
- Failed test cases have defect reports where applicable.
- Blocked and not-executed test cases are clearly identified.
- Important defects and limitations are documented.
- Test execution results are summarized.

## 9. Defect Reporting

Reproducible issues identified during testing will be documented with:

- Defect ID
- Defect title
- Description
- Preconditions
- Steps to reproduce
- Expected result
- Actual result
- Severity
- Priority
- Screenshots or supporting evidence
- Defect status

Defects will be maintained under `08_Bug_Reports/`.

## 10. Test Deliverables

- Project Overview
- Test Plan
- Test Strategy
- Test Environment
- Risk Assessment
- Functional Requirements
- Test Scenarios
- Detailed Test Cases
- Test Data
- Test Execution Report
- Defect Reports
- Exploratory Testing Notes
- Regression Test Suite
- Requirements Traceability Matrix
- Test Summary Report
- Test Evidence

## 11. Test Status Definitions

| Status | Meaning |
|---|---|
| PASS | Actual result matches expected result |
| FAIL | Actual result does not match expected result |
| BLOCKED | Testing cannot be completed due to an access or environment limitation |
| NOT RUN | Test case has not been executed |
| NOT APPLICABLE | Test case does not apply to the available functionality |

## 12. Project Status

The project is currently in progress. Test planning, test design, execution, and reporting documents will be updated as testing progresses.

Final test results will reflect actual execution activities.