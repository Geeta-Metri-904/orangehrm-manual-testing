# OrangeHRM – End-to-End Manual Testing Project

## Project Overview

This repository contains an end-to-end manual testing project based on the OrangeHRM Open Source Demo application.

The project demonstrates practical QA activities, including requirement analysis, test planning, test scenario design, test case preparation, manual execution, defect reporting, exploratory testing, regression testing, and test reporting.

| Item | Details |
|---|---|
| Application | OrangeHRM Open Source Demo |
| Application URL | https://opensource-demo.orangehrmlive.com/ |
| Testing Type | Manual Testing |
| Testing Approach | Functional and End-to-End Testing |
| Modules Covered | Login, PIM, Admin, Leave, Recruitment |
| Project Status | Execution documented; outstanding items recorded |

## Modules Covered

| Module | Testing Coverage |
|---|---|
| Login | Authentication, field validation, password masking, password reset, logout |
| PIM | Employee creation, search, details, updates, pagination, permissions |
| Admin | User management, search, roles, status, permissions |
| Leave | Leave application, entitlements, reports, approval, rejection, configuration |
| Recruitment | Candidate creation, search, validation, resume upload, status updates |

Additional exploratory observations are documented for the Login module.

## Test Execution Summary

A total of 92 test cases have recorded statuses. Of these, 90 have definitive PASS or FAIL results, one is blocked and one needs further verification.

| Module | Total | PASS | FAIL | BLOCKED | NEEDS FURTHER VERIFICATION | NOT RUN |
|---|---:|---:|---:|---:|---:|---:|
| Login | 13 | 11 | 1 | 0 | 1 | 0 |
| PIM | 13 | 12 | 0 | 1 | 0 | 0 |
| Admin | 18 | 18 | 0 | 0 | 0 | 0 |
| Leave | 30 | 30 | 0 | 0 | 0 | 0 |
| Recruitment | 18 | 18 | 0 | 0 | 0 | 0 |
| **Total** | **92** | **89** | **1** | **1** | **1** | **0** |

### Outstanding Items

- **FAIL – TC-LOGIN-011:** Password reset request failed in the public demo environment. The issue is documented in [GitHub Issue #1](https://github.com/Geeta-Metri-904/orangehrm-manual-testing/issues/1).
- **BLOCKED – TC_PIM_012:** Permission testing could not be completed because a separate restricted user account was unavailable.
- **NEEDS FURTHER VERIFICATION – TC-LOGIN-013:** Browser Back navigation after logout requires additional verification.

## Recruiter Quick Start

1. Read the [test plan](02_Test_Planning/Test_Plan.md) and [risk assessment](02_Test_Planning/Risk_Assessment.md).
2. Review the [login test cases](05_Test_Cases/Login_Test_Cases.md) and their evidence links.
3. Check the [execution report](07_Test_Execution/Test_Execution_Report.md), [defect log](08_Bug_Reports/Defect_Log.md) and [traceability matrix](11_Traceability_Matrix/RTM.md).
4. Review the [regression suite](10_Regression_Testing/Regression_Suite.md) and [test summary](12_Test_Summary/Test_Summary_Report.md).

The recorded outcomes describe a public demo session. Individual execution dates were not consistently recorded. The password-reset observation requires confirmation, and the restricted-account case remains blocked.

## Testing Activities

- Requirement identification and analysis
- Test planning and test strategy
- Test scenario preparation
- Detailed test case design
- Positive and negative testing
- Test data preparation
- Manual test execution
- Defect reporting
- Exploratory testing
- Regression testing
- Requirements Traceability Matrix (RTM)
- Test summary and evidence documentation

## Project Documentation

| Document | Link |
|---|---|
| Application Overview | [View](01_Project_Overview/Application_Overview.md) |
| Project Objectives | [View](01_Project_Overview/Project_Objectives.md) |
| Testing Scope | [View](01_Project_Overview/Testing_Scope.md) |
| Test Plan | [View](02_Test_Planning/Test_Plan.md) |
| Test Strategy | [View](02_Test_Planning/Test_Strategy.md) |
| Test Environment | [View](02_Test_Planning/Test_Environment.md) |
| Risk Assessment | [View](02_Test_Planning/Risk_Assessment.md) |
| Functional Requirements | [View](03_Requirements/Functional_Requirements.md) |
| Test Scenarios | [View folder](04_Test_Scenarios/) |
| Detailed Test Cases | [View folder](05_Test_Cases/) |
| Test Data | [View](06_Test_Data/Test_Data.md) |
| Test Execution Report | [View](07_Test_Execution/Test_Execution_Report.md) |
| Defect Log | [View](08_Bug_Reports/Defect_Log.md) |
| Exploratory Testing Notes | [View](09_Exploratory_Testing/Exploratory_Testing_Notes.md) |
| Regression Suite | [View](10_Regression_Testing/Regression_Suite.md) |
| Requirements Traceability Matrix | [View](11_Traceability_Matrix/RTM.md) |
| Test Summary Report | [View](12_Test_Summary/Test_Summary_Report.md) |
| Test Evidence | [View](13_Evidence/README.md) |

## Test Evidence

Screenshots captured during actual test execution are organized by module under `13_Evidence/`.

The evidence includes login validation, employee management, user administration, leave workflows, and recruitment activities.

## Tools and Technologies

- OrangeHRM Open Source Demo
- Google Chrome
- GitHub
- Markdown
- Manual Testing Techniques

## Testing Limitations

- Testing was performed using a publicly available demo environment.
- Demo records may be shared with other users or reset periodically.
- Some role-based scenarios depend on the availability of user accounts and permissions.
- Email-related functionality depends on the demo application's configuration.
- Performance, security, API, database, and automation testing are outside this project's scope.

## Important Notes

- Only synthetic test data was intended for testing.
- No company-confidential information is included.
- Results reflect the behavior observed during the testing period.
- Failed, blocked, and further-verification scenarios are documented rather than presented as passed.

## Author

**Geeta Metri**

GitHub: https://github.com/Geeta-Metri-904