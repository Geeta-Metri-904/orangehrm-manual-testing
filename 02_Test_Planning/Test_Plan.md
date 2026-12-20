# Test Plan – OrangeHRM

## 1. Project Overview

This project involved end-to-end manual testing of the OrangeHRM application. The objective was to validate important HR workflows, identify defects, and document testing activities using standard QA practices.

| Item | Details |
|---|---|
| Application | OrangeHRM Open Source Demo |
| Application URL | https://opensource-demo.orangehrmlive.com/ |
| Testing Type | Manual Testing |
| Testing Approach | Functional and End-to-End Testing |
| Project Status | Execution documented; outstanding items remain |

## 2. Testing Objectives

- Verify that the application's major features work as expected.
- Validate important end-to-end HR workflows.
- Verify positive and negative scenarios.
- Check field validations and error messages.
- Verify data creation, update, search, and other available operations.
- Identify and document reproducible issues.
- Perform regression testing on important workflows.
- Maintain test cases, test data, execution results, and traceability.

## 3. Testing Scope

### In Scope

The following modules and functionality were covered:

| Module | Testing Coverage |
|---|---|
| Login | Login validation, password masking, Forgot Password, logout, and session handling |
| PIM | Employee listing, creation, search, details, updates, pagination, and permissions |
| Admin | User listing, search, creation, validation, roles, status, updates, and permissions |
| Leave | Leave application, leave records, approvals, cancellation, entitlements, reports, configuration, and leave assignment |
| Recruitment | Candidate listing, search, creation, validation, details, updates, resume upload, and status changes |

### Out of Scope

- Performance and load testing
- Security penetration testing
- API and database testing
- Source code testing
- Automated testing
- Mobile application testing
- Third-party integration testing
- Production environment testing

## 4. Testing Approach

The following testing activities were performed:

1. **Functional Testing:** Verified that application features worked according to expected behavior.
2. **Positive Testing:** Verified functionality using valid inputs.
3. **Negative Testing:** Checked application behavior using invalid, missing, or unexpected inputs.
4. **UI Testing:** Checked page layouts, labels, buttons, fields, and navigation.
5. **End-to-End Testing:** Validated complete user workflows across related application features.
6. **Exploratory Testing:** Performed one documented exploratory session on the Login module. Four observations were recorded; no completed exploratory sessions are claimed for other modules.
7. **Regression Testing:** Re-tested important functionality to check for unexpected behavior.

## 5. Test Environment

Testing was performed using the publicly available OrangeHRM demo application.

| Item | Details |
|---|---|
| Application | OrangeHRM Open Source Demo |
| Environment | Public Demo |
| Browser | Google Chrome |
| Operating System | Windows |
| Testing Type | Manual |
| Test Data | Synthetic test data |

Detailed environment information is maintained in `Test_Environment.md`.

**Recorded manual execution date:** Sunday, 13 December 2026.

## 6. Test Data

Synthetic test data was prepared and used based on the functionality being tested.

Examples include:

- Valid and invalid login details
- Employee names and employee IDs
- Usernames and user roles
- Leave application details
- Candidate information
- Invalid and boundary-value inputs

Test data is documented in `06_Test_Data/Test_Data.md`.

## 7. Entry Criteria

The following conditions were considered before test execution:

- The application was accessible.
- Required login access was available.
- The functionality under test was available.
- Relevant test scenarios and test cases were prepared.
- Required test data was available.

## 8. Exit Criteria

Testing was considered complete when:

- Planned test cases were executed or their final status was documented.
- Actual results were recorded.
- Failed test cases and identified issues were documented.
- Blocked test cases were clearly identified with their limitations.
- Test cases requiring further verification were recorded.
- Not-run test cases were identified.
- Test execution results were summarized.

## 9. Defect and Issue Reporting

Issues identified during testing were documented with relevant details, including:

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

Defect reports are maintained under `08_Bug_Reports/`.

Failed cases, blocked scenarios, and cases requiring further verification were tracked separately through their execution status and supporting notes.

## 10. Test Deliverables

The project deliverables include:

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
| PASS | Actual result matched the expected result |
| FAIL | Actual result did not match the expected result |
| BLOCKED | Testing could not be completed due to an access or environment limitation |
| NEEDS FURTHER VERIFICATION | The observed behavior requires additional validation before a final conclusion |
| NOT RUN | Test case was not executed |
| NOT APPLICABLE | Test case did not apply to the available functionality |

## 12. Project Completion

The planned manual testing activities were performed, and the execution results were documented. Failed, blocked, and further-verification cases remain clearly identified in the execution report.

The final report records passed, failed, blocked and further-verification cases. No cases are recorded as not run. Identified issues and testing limitations were recorded in the relevant project documents.