# Application Overview – OrangeHRM

## 1. Introduction

OrangeHRM is a Human Resource Management (HRM) application used by organizations to manage employee information and HR-related operations.

The application provides functionality for employee management, user administration, leave management, recruitment, and other HR activities.

This project uses the publicly available OrangeHRM Open Source Demo application to perform manual testing and validate selected application workflows.

## 2. Application Details

| Item | Details |
|---|---|
| Application Name | OrangeHRM |
| Application Type | Web-based HR Management System |
| Application URL | https://opensource-demo.orangehrmlive.com/ |
| Application Version | Public demo version; exact version not confirmed |
| Application Environment | Public Demo |
| Testing Type | Manual Testing |
| Testing Approach | Functional and End-to-End Workflow Testing |

## 3. Application Modules

The application provides different modules to support HR operations.

The following modules are considered in this project:

| Module | Description | Project Coverage |
|---|---|---|
| Login | Allows users to access the application using valid credentials. | Functional Testing |
| PIM | Supports employee information management, including employee creation, search and updates. | Functional Testing |
| Admin | Provides user administration and access management functionality. | Functional Testing |
| Leave | Supports leave applications, approvals, entitlements and leave administration. | Functional Testing |
| Recruitment | Supports candidate management and recruitment-related activities. | Functional Testing |
| Dashboard | Displays application information, widgets and navigation options. | Not included in documented test coverage |
| Time | Provides time and attendance-related functionality. | Not included in documented test coverage |
| My Info | Allows employees to view and manage their personal information. | Not included in documented test coverage |

Detailed testing coverage is documented in the Testing Scope document. A total of 92 functional test cases have recorded execution statuses across Login, PIM, Admin, Leave, and Recruitment. Exploratory testing was documented for Login only, with four observations. Dashboard, Time, and My Info are listed as application modules but were not included in the documented test execution.

## 4. Application Users and Access

OrangeHRM supports role-based access to application functionality.

User access and available actions depend on the assigned role and permissions.

This project considers user access and permissions while validating relevant application workflows.

The availability of user roles and permissions depends on the accounts provided by the public demo environment.

## 5. Testing Activities

The application was evaluated through the following manual testing activities:

- Functional Testing
- Positive and Negative Testing
- Input Validation Testing
- UI Testing
- End-to-End Workflow Testing
- Exploratory Testing (Login module only; four observations documented)
- Regression Testing
- Role-Based Access Testing (where the required accounts were available)

## 6. Application Limitations

The following limitations are considered while testing the public demo application:

- The application is accessed through a publicly available demo environment.
- Demo records may be shared with other users.
- Application data may be reset periodically.
- Some features may be restricted based on available user permissions.
- Application functionality and UI may change over time.
- The exact application version may not be available.
- Test execution results reflect the behavior observed during the testing period.

## 7. Application Reference

**Application:** OrangeHRM Open Source Demo

**URL:** https://opensource-demo.orangehrmlive.com/