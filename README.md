# OrangeHRM – End-to-End Manual Testing Project

## Project Overview

This repository contains an end-to-end manual testing project based on the OrangeHRM Open Source Demo application.

The project demonstrates practical QA activities, including test planning, requirement analysis, test scenario design, detailed test case preparation, manual execution, defect reporting, exploratory testing, regression testing, and test reporting.

**Application:** OrangeHRM Open Source Demo  
**Application URL:** https://opensource-demo.orangehrmlive.com/  
**Testing Type:** Manual Testing  
**Testing Approach:** End-to-End Product Testing  
**Project Status:** In Progress

## Modules Covered

The following application modules are included in the testing scope:

| Module | Testing Coverage |
|---|---|
| Login | Authentication, field validations, logout |
| PIM | Employee creation, search, update, details, pagination |
| Admin | User management, roles, status, permissions |
| Leave | Leave application, leave records, approval and rejection |
| Recruitment | Candidate creation, search, details, recruitment status |

Additional exploratory coverage may include Dashboard, Time, and My Info.

## Testing Activities

- Test planning and strategy
- Functional requirement identification
- Test scenario preparation
- Detailed test case design
- Positive and negative testing
- Test data preparation
- Manual test execution
- Defect reporting
- Exploratory testing
- Regression testing
- Requirements Traceability Matrix (RTM)
- Test execution reporting
- Test evidence documentation

## Repository Structure

```text
orangehrm-manual-testing/
│
├── 01_Project_Overview/
├── 02_Test_Planning/
├── 03_Requirements/
├── 04_Test_Scenarios/
├── 05_Test_Cases/
├── 06_Test_Data/
├── 07_Test_Execution/
├── 08_Bug_Reports/
├── 09_Exploratory_Testing/
├── 10_Regression_Testing/
├── 11_Traceability_Matrix/
├── 12_Test_Summary/
├── 13_Evidence/
│   ├── Login/
│   ├── PIM/
│   ├── Admin/
│   ├── Leave/
│   └── Recruitment/
│
└── README.md
```

## Current Test Execution Status

| Module | Total Cases |   PASS | FAIL | BLOCKED | NEEDS FURTHER VERIFICATION | NOT RUN |
|---|---:|-------:|---:|---:|---:|--------:|
| Login | 13 |     11 | 1 | 0 | 1 |       0 |
| PIM | 13 |     11 | 0 | 1 | 0 |       0 |
| Admin | 18 |     17 | 0 | 0 | 0 |       0 |
| Leave | 30 |     30 | 0 | 0 | 0 |       0 |
| Recruitment | 18 |     18 | 0 | 0 | 0 |       0 |
| **Total** | **92** | **89** | **1** | **1** | **1** |   **0** |** |

## Tools and Technologies

- OrangeHRM Open Source Demo
- Google Chrome
- GitHub
- Markdown
- Manual Testing Techniques

## Project Objectives

- Demonstrate end-to-end manual testing skills.
- Prepare structured test documentation.
- Validate important HR application workflows.
- Identify and report reproducible defects.
- Maintain requirement-to-test-case traceability.
- Document test execution and regression results.

## Important Notes

- This project uses a public demo environment.
- Only synthetic test data is used.
- Existing shared records are not intentionally modified or deleted.
- Test results are updated based on actual execution.
- The repository is an independent practice project and does not contain company-confidential information.

## Author

**Geeta Metri**

GitHub: https://github.com/Geeta-Metri-904
