# Functional Requirements – OrangeHRM

## 1. Introduction

This document defines the functional requirements identified for the selected OrangeHRM modules.

These requirements were used as the basis for preparing test scenarios and detailed test cases. They cover the expected application behavior for Login, PIM, Admin, Leave, and Recruitment.

The requirements were identified based on the functionality available in the public demo application and the selected project scope.

## 2. Login Module

| Requirement ID | Functional Requirement |
|---|---|
| FR-LOGIN-001 | The application should display the login page when the application URL is accessed. |
| FR-LOGIN-002 | The application should allow users to log in using valid credentials. |
| FR-LOGIN-003 | The application should prevent login using invalid credentials. |
| FR-LOGIN-004 | The application should validate mandatory username and password fields. |
| FR-LOGIN-005 | The password field should mask entered characters. |
| FR-LOGIN-006 | The application should provide a Forgot Password option when available. |
| FR-LOGIN-007 | The application should allow logged-in users to log out. |
| FR-LOGIN-008 | The application should prevent access to authenticated pages after logout without a valid login session. |

## 3. PIM Module

| Requirement ID | Functional Requirement |
|---|---|
| FR-PIM-001 | The application should display the employee list. |
| FR-PIM-002 | The application should allow authorized users to create employees. |
| FR-PIM-003 | The application should validate mandatory fields during employee creation. |
| FR-PIM-004 | The application should support employee search by name and employee ID. |
| FR-PIM-005 | The application should display employee details. |
| FR-PIM-006 | The application should allow authorized users to update employee information. |
| FR-PIM-007 | The application should retain updated employee information. |
| FR-PIM-008 | The application should handle invalid employee search inputs appropriately. |
| FR-PIM-009 | The application should allow users to cancel employee creation. |
| FR-PIM-010 | The application should handle searches with no matching employee records. |
| FR-PIM-011 | The application should support employee list pagination. |
| FR-PIM-012 | The application should restrict employee operations based on user permissions. |

## 4. Admin Module

| Requirement ID | Functional Requirement |
|---|---|
| FR-ADMIN-001 | The application should provide access to the Admin module for authorized users. |
| FR-ADMIN-002 | The application should display the available system users. |
| FR-ADMIN-003 | The application should support user search by username. |
| FR-ADMIN-004 | The application should support user filtering by role and status where available. |
| FR-ADMIN-005 | The application should allow authorized users to create application users. |
| FR-ADMIN-006 | The application should validate mandatory fields during user creation. |
| FR-ADMIN-007 | The application should prevent duplicate usernames. |
| FR-ADMIN-008 | The application should provide available user roles and statuses. |
| FR-ADMIN-009 | The application should display saved user details. |
| FR-ADMIN-010 | The application should allow authorized users to update user information. |
| FR-ADMIN-011 | The application should support resetting user search filters. |
| FR-ADMIN-012 | The application should support pagination in the user list. |
| FR-ADMIN-013 | The application should restrict user management actions based on permissions. |
| FR-ADMIN-014 | The application should allow authorized administrators to change an existing user's status. |

## 5. Leave Module

| Requirement ID | Functional Requirement |
|---|---|
| FR-LEAVE-001 | The application should provide access to Leave functionality based on user permissions. |
| FR-LEAVE-002 | The application should display the Leave List page. |
| FR-LEAVE-003 | The application should allow eligible users to apply for leave. |
| FR-LEAVE-004 | The application should validate mandatory leave application fields. |
| FR-LEAVE-005 | The application should validate the selected leave type. |
| FR-LEAVE-006 | The application should validate the selected leave date range. |
| FR-LEAVE-007 | The application should apply configured leave balance rules. |
| FR-LEAVE-008 | The application should support searching leave records using available filters. |
| FR-LEAVE-009 | The application should display leave records for the selected employee. |
| FR-LEAVE-010 | The application should display the current status of a leave application. |
| FR-LEAVE-011 | The application should allow authorized users to approve pending leave applications. |
| FR-LEAVE-012 | The application should allow authorized users to reject pending leave applications. |
| FR-LEAVE-013 | The application should support leave cancellation where permitted. |
| FR-LEAVE-014 | The application should display available leave balance information. |
| FR-LEAVE-015 | The application should restrict leave actions based on user permissions. |
| FR-LEAVE-016 | The application should allow authorized users to add leave entitlements for employees. |
| FR-LEAVE-017 | The application should display leave entitlement details for selected employees. |
| FR-LEAVE-018 | The application should display leave entitlement details for the logged-in user. |
| FR-LEAVE-019 | The application should generate leave entitlement and usage reports based on selected criteria. |
| FR-LEAVE-020 | The application should generate leave entitlement and usage reports for the logged-in user. |
| FR-LEAVE-021 | The application should display leave period configuration details. |
| FR-LEAVE-022 | The application should display available leave types and their management options. |
| FR-LEAVE-023 | The application should display and support work week configuration. |
| FR-LEAVE-024 | The application should display configured holidays and available management options. |
| FR-LEAVE-025 | The application should allow authorized users to assign leave to employees. |

## 6. Recruitment Module

| Requirement ID | Functional Requirement |
|---|---|
| FR-REC-001 | The application should provide access to Recruitment functionality based on user permissions. |
| FR-REC-002 | The application should display the Candidates page. |
| FR-REC-003 | The application should support candidate search by name. |
| FR-REC-004 | The application should support candidate filtering by available vacancy and status. |
| FR-REC-005 | The application should allow authorized users to add candidates. |
| FR-REC-006 | The application should validate mandatory candidate details. |
| FR-REC-007 | The application should validate candidate email format where applicable. |
| FR-REC-008 | The application should validate candidate contact details where applicable. |
| FR-REC-009 | The application should support resume upload where available. |
| FR-REC-010 | The application should display saved candidate details. |
| FR-REC-011 | The application should allow authorized users to update candidate information. |
| FR-REC-012 | The application should support recruitment status changes through available actions. |
| FR-REC-013 | The application should allow users to add notes to candidate records where available. |
| FR-REC-014 | The application should display the updated candidate status. |
| FR-REC-015 | The application should support candidate list pagination. |
| FR-REC-016 | The application should display available candidate actions based on user permissions and candidate status. |

## 7. Requirement Coverage Notes

- The requirements cover the five main modules included in the project scope.
- Role-based functionality was considered where the required user access was available.
- Some requirements could not be fully validated because of demo access limitations.
- Requirements were retained even when their related test cases were blocked, failed, not run, or required further verification.
- Final test execution results are documented separately in `07_Test_Execution/Test_Execution_Report.md`.