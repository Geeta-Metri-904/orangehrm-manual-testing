# Testing Scope – OrangeHRM

## 1. Introduction

This document defines the scope of manual testing for the OrangeHRM application.

The project focuses on functional and end-to-end testing of Login, PIM, Admin, Leave, and Recruitment using the public OrangeHRM demo application. A total of 92 test cases have recorded execution statuses.

Exploratory testing observations are documented for the Login module only. No completed exploratory testing sessions are claimed for other modules.

## 2. In-Scope Modules

The following modules are included in the current testing scope.

### 2.1 Login

- Login with valid credentials
- Login with invalid credentials
- Mandatory field validation
- Password masking
- Logout functionality
- Session handling
- Browser navigation after logout
- Password reset functionality

### 2.2 PIM

- View employee list
- Add employee
- Validate mandatory fields
- Search employee records
- Search using employee details
- View employee details
- Update employee information
- Verify saved employee information
- Pagination
- Role-based access and permissions (where suitable accounts were available)

### 2.3 Admin

- View user records
- Search users
- Add users
- Validate mandatory fields
- Verify user role options
- Verify user status options
- Update existing user details
- Change user status
- Reset functionality
- Pagination
- Verify available actions based on user permissions

### 2.4 Leave

- Apply for leave
- View leave records
- Search and filter leave records
- Verify leave application status
- Approve leave applications
- Reject leave applications
- Cancel leave applications
- Verify leave entitlements
- Add and view leave entitlements
- View leave reports
- Configure leave period
- Configure leave types
- Configure work week
- Configure holidays
- Assign leave to employees
- Validate leave dates and leave period restrictions
- Verify employee access to leave functionality using the available demo accounts

### 2.5 Recruitment

- View candidate records
- Search candidates
- Add candidates
- Validate mandatory fields
- View candidate details
- Update candidate details
- Change candidate status
- Verify available candidate actions
- Verify updated candidate information

## 3. Exploratory Testing Coverage

Exploratory testing was documented for the Login module only, to identify usability and navigation-related observations. No completed exploratory testing sessions are claimed for Dashboard, Time, My Info, or other modules.

The observations are documented separately in the [Exploratory Testing Notes](../09_Exploratory_Testing/Exploratory_Testing_Notes.md).

## 4. In-Scope Testing Activities

The following testing activities are included:

### Functional Testing
Verify that application features work as expected.

### Positive Testing
Verify application behavior using valid input data.

### Negative Testing
Verify application behavior using invalid, missing, or unexpected input data.

### UI Testing
Verify page elements, labels, buttons, fields, navigation, and displayed messages.

### Input Validation Testing
Verify field validations, mandatory fields, and accepted input formats.

### Workflow Testing
Verify that related application actions work correctly as part of a complete workflow.

### End-to-End Testing
Validate complete user workflows from the starting action to the expected outcome.

### Exploratory Testing
Exploratory testing was documented for the Login module only. The session focused on login validation, UI behavior, password visibility, and browser navigation after logout. Four observations were recorded. No completed exploratory testing sessions are claimed for Dashboard, Time, My Info, or other modules.

### Regression Testing
Re-test selected important functionality to check whether existing features continue to work as expected.

## 5. Out-of-Scope Activities

The following activities are not included in this manual testing project:

- Performance and load testing
- Security penetration testing
- API testing
- Database testing
- Source code testing
- Automated testing
- Mobile application testing
- Third-party integration testing
- Production environment testing
- Formal accessibility certification and compliance testing

## 6. Testing Environment and Limitations

- Testing was performed using the public OrangeHRM demo application.
- Only functionality available through the demo account was tested.
- Role-based scenarios depended on available user accounts and permissions.
- Shared demo records were not intentionally modified or deleted unless required for testing.
- Application data could be changed or reset by other demo users.
- Some functionality was restricted by the demo environment.
- Email-related functionality depended on the demo application's configuration.
- Unavailable functionality and access limitations were documented.
- Test results reflected the behavior observed during actual execution.

## 7. Scope Prioritization

| Priority | Testing Area | Reason |
|---|---|---|
| High | Login and PIM | Application access and employee management workflows |
| High | Admin | User management and access control |
| High | Leave | Employee leave workflows and leave administration |
| Medium | Recruitment | Candidate management and recruitment workflows |


## 8. Entry Criteria

- The OrangeHRM demo application is accessible.
- Valid demo login credentials are available.
- Required modules are accessible.
- Initial application familiarization is completed.
- Test scenarios and test cases are prepared for the selected functionality.

## 9. Exit Criteria

Testing was considered complete for this project when:

- Planned test cases were executed, or their final status was documented.
- Actual results and execution statuses were recorded.
- Identified defects were documented with supporting details.
- Failed, blocked, and further-verification cases were clearly identified.
- Not-run test cases were documented.
- Test execution results were reviewed.
- The Test Summary Report was prepared.

## 10. Scope Completion

The selected testing scope was evaluated based on the availability of documented requirements, test scenarios, detailed test cases, execution results, supporting evidence, and documented defects or environment limitations.

- Documented requirements
- Prepared test scenarios
- Detailed test cases
- Recorded execution results
- Supporting evidence where applicable
- Documented defects and environment limitations, if identified

Actual test coverage and execution status are reflected in the Requirements Traceability Matrix and Test Summary Report. The documented outstanding items are one failed Login case, one blocked PIM permission case, and one Login case requiring further verification.