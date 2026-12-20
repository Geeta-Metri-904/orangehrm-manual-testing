# OrangeHRM Manual Testing

Functional QA portfolio project covering core HR workflows in the [OrangeHRM public demo](https://opensource-demo.orangehrmlive.com/).

**Execution date** · 13 December 2026  
**Environment** · Windows · Google Chrome  
**Scope** · Login, PIM, Admin, Leave, Recruitment

## Test results

| Module | Cases | Passed | Failed | Blocked | Needs verification |
|---|---:|---:|---:|---:|---:|
| Login | 13 | 11 | 1 | 0 | 1 |
| PIM | 13 | 12 | 0 | 1 | 0 |
| Admin | 18 | 18 | 0 | 0 | 0 |
| Leave | 30 | 30 | 0 | 0 | 0 |
| Recruitment | 18 | 18 | 0 | 0 | 0 |
| **Total** | **92** | **89** | **1** | **1** | **1** |

All 92 cases have recorded statuses. 90 have definitive pass or fail results. The public demo has shared data and limited account access.

## Testing highlights

- Designed functional and negative test cases across five modules.
- Maintained requirement-to-test traceability and a 20-case regression suite.
- Documented exploratory observations for Login.
- Recorded the password reset failure for investigation in [Issue #1](https://github.com/Geeta-Metri-904/orangehrm-manual-testing/issues/1).
- Tracked the blocked PIM permission case and the Login case requiring further verification.

## Explore the work

| Area | Documents |
|---|---|
| Planning | [Scope](01_Project_Overview/Testing_Scope.md) · [Test plan](02_Test_Planning/Test_Plan.md) · [Risk assessment](02_Test_Planning/Risk_Assessment.md) |
| Design | [Requirements](03_Requirements/Functional_Requirements.md) · [Scenarios](04_Test_Scenarios/) · [Test cases](05_Test_Cases/) · [Test data](06_Test_Data/Test_Data.md) |
| Execution | [Execution report](07_Test_Execution/Test_Execution_Report.md) · [Evidence](13_Evidence/README.md) |
| Investigation | [Defect log](08_Bug_Reports/Defect_Log.md) · [Exploratory notes](09_Exploratory_Testing/Exploratory_Testing_Notes.md) |
| Coverage | [Regression suite](10_Regression_Testing/Regression_Suite.md) · [Traceability matrix](11_Traceability_Matrix/RTM.md) |
| Reporting | [Test summary](12_Test_Summary/Test_Summary_Report.md) · [Environment](02_Test_Planning/Test_Environment.md) |

Read the [testing decisions and findings](12_Test_Summary/Testing_Decisions_and_Findings.md) for observations and follow-up plans.

## Outstanding work

- **TC-LOGIN-011** — Password reset request returned an error. The cause remains unconfirmed in the demo environment.
- **TC_PIM_012** — Restricted-account access was unavailable for permission testing.
- **TC-LOGIN-013** — Browser Back navigation after logout requires further verification.

## Scope and limitations

Testing used the public demo and synthetic data. Screenshots are available for representative cases. Shared records may change or reset. API, database, performance and automated testing are outside the scope of this project.

## Author

**Geeta Metri** · [GitHub profile](https://github.com/Geeta-Metri-904)
