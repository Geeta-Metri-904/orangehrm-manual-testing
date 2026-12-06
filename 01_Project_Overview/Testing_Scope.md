# Testing Scope – OrangeHRM

## 1. In-Scope Testing

The following functionality is included in this project.

### Login
- Login with valid credentials
- Login with invalid credentials
- Mandatory field validation
- Password masking
- Logout functionality
- Session and browser navigation checks

### PIM
- View employee list
- Add employee
- Validate mandatory fields
- Search employee records
- View employee details
- Update employee details
- Verify saved employee information

### Admin
- View user records
- Search users
- Add user, if permitted
- Validate mandatory fields
- Verify user role and status options

### Leave
- View leave records
- Apply for leave, if permitted
- Validate leave dates
- Cancel leave request, if permitted
- Verify leave request status

### Recruitment
- View candidate records
- Search candidates
- Add candidate, if permitted
- Validate mandatory fields
- View candidate details

### Additional Exploratory Coverage
- Dashboard
- Time
- My Info

## 2. Testing Types
# Testing Scope – OrangeHRM

## 1. Introduction

This document defines the scope of manual testing for the OrangeHRM application.

It identifies the modules and functionalities included in the project, along with testing activities that are outside the current scope.

## 2. In-Scope Modules

The following modules are selected for functional and end-to-end testing.

| Module | Functional Areas |
|---|---|
| Login | Valid login, invalid login, mandatory field validation, logout |
| PIM | Employee list, employee creation, employee search, employee details, employee update, pagination, permissions |
| Admin | User listing, user creation, user search, user update, roles, user status, permissions |
| Leave | Leave application, leave list, leave status, leave approval and rejection, leave balance |
| Recruitment | Candidate creation, candidate search, candidate details, candidate update, recruitment status |

### Additional Exploratory Coverage

The following modules may be included in exploratory testing depending on available access and time:

| Module | Exploratory Areas |
|---|---|
| Dashboard | Dashboard display, navigation, available widgets |
| Time | Time-related screens, available actions, validations |
| My Info | Personal information display and available update options |

## 3. In-Scope Testing Activities

The following testing activities are included:

### Functional Testing
Verify that the available application features work as expected.

### Positive Testing
Verify application behavior using valid input data.

### Negative Testing
Verify application behavior using invalid, missing, or unexpected input data.

### UI Testing
Verify page elements, labels, buttons, fields, navigation, and displayed messages.

### End-to-End Testing
Validate complete workflows from the user's starting action to the expected outcome.

### Exploratory Testing
Explore application functionality to identify issues not covered by predefined test cases.

### Regression Testing
Re-test important existing functionality to verify that it continues to work as expected.

## 4. Out-of-Scope Activities

The following activities are not included in this project:

- Performance and load testing
- Security penetration testing
- API testing
- Database testing
- Source code testing
- Mobile application testing
- Automated testing
- Third-party integration testing
- Production environment testing
- Accessibility certification and formal compliance testing

## 5. Testing Boundaries and Limitations

- Testing will be performed using the public OrangeHRM demo application.
- Only functionality available through the demo account will be tested.
- Role-based scenarios will depend on available user accounts and permissions.
- Shared demo records will not be modified or deleted unless created specifically for testing.
- Application data may be reset or changed by other demo users.
- Any unavailable functionality or access limitation will be documented.
- Test results will reflect the behavior observed during actual execution.

## 6. Scope Prioritization

Testing will prioritize the following areas:

| Priority | Testing Area | Reason |
|---|---|---|
| High | Login and PIM | Important application access and employee management workflows |
| High | Admin | User management and access control |
| High | Leave | Important employee leave workflows |
| Medium | Recruitment | Candidate and recruitment workflows |
| Medium | Dashboard, Time, My Info | Additional exploratory coverage |

## 7. Scope Completion

The scope will be considered covered when the selected functionality has:

- Documented requirements
- Prepared test scenarios
- Detailed test cases
- Recorded execution results
- Supporting evidence where applicable
- Documented defects and limitations, if identified

The actual coverage will be reflected in the Requirements Traceability Matrix and Test Summary Report.
- Functional Testing
- Positive Testing
- Negative Testing
- UI Testing
- Input Validation Testing
- Workflow Testing
- Exploratory Testing
- Regression Testing

## 3. Out of Scope

The following activities are excluded:

- Performance and load testing
- Security penetration testing
- Automated testing
- Database testing
- Source code testing
- Destructive testing
- Testing restricted functionality without access

## 4. Entry Criteria

- Application is accessible.
- Valid demo login credentials are available.
- Required modules are accessible.
- Initial application exploration is completed.

## 5. Exit Criteria

- Planned test cases are executed where possible.
- Actual results are documented.
- Defects are recorded with supporting evidence.
- Blocked and unexecuted cases are identified.
- Test execution summary is prepared.

## 6. Environment Limitations

The public demo may have shared data, restricted permissions or temporary availability issues. These limitations will be recorded in the execution report.