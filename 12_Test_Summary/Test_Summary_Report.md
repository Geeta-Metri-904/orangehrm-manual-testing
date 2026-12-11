# Test Summary Report – OrangeHRM

## 1. Project Overview

This project focuses on end-to-end manual testing of the OrangeHRM application.

Testing includes Login, PIM, Admin, Leave, and Recruitment modules.

**Application:** OrangeHRM Open Source Demo  
**Testing Type:** Manual Testing  
**Environment:** Public Demo  
**Project Status:** Completed

## 2. Testing Scope

The project covers:

- Functional testing
- Positive and negative testing
- UI testing
- End-to-end testing
- Exploratory testing
- Regression testing

## 3. Test Execution Summary

The following results reflect the recorded execution status of the 92 detailed test cases.

| Module | Total | PASS | FAIL | BLOCKED | NEEDS FURTHER VERIFICATION | NOT RUN |
|---|---:|---:|---:|---:|---:|---:|
| Login | 13 | 11 | 1 | 0 | 1 | 0 |
| PIM | 13 | 12 | 0 | 1 | 0 | 0 |
| Admin | 18 | 18 | 0 | 0 | 0 | 0 |
| Leave | 30 | 30 | 0 | 0 | 0 | 0 |
| Recruitment | 18 | 18 | 0 | 0 | 0 | 0 |
| **Total** | **92** | **89** | **1** | **1** | **1** | **0** |

## 4. PIM Testing Summary

A total of 13 PIM test cases were documented and executed.

- 12 test cases passed.
- 1 test case was blocked because a restricted user account was unavailable.
- No failed test cases were recorded.

## 5. Defect Summary

| Metric | Count |
|---|---:|
| Defects Identified | 1 |
| Open Defects | 1 |
| Fixed Defects | 0 |
| Retested Defects | 0 |

One Login issue related to the Forgot Password functionality was documented in GitHub Issue #1.

The issue remains open because the cause of the failure has not been confirmed.

## 6. Testing Limitations

- Testing is performed on a publicly available demo environment.
- Demo records may be reset or modified by other users.
- Some role-based scenarios require additional accounts.
- Some functionality may not be available with the demo account.
- Performance, security, and API testing are outside the project scope.

## 7. Additional Testing Activities

- Exploratory testing observations were documented for the Login module.
- A regression suite containing 20 selected test cases was prepared.
- Requirements traceability was documented using the RTM.
- Test evidence was organized by module.

## 8. Conclusion

Manual testing was completed for the Login, PIM, Admin, Leave, and Recruitment modules of the OrangeHRM application.

A total of 92 test cases were documented and executed. The recorded results include 89 PASS, 1 FAIL, 1 BLOCKED, and 1 NEEDS FURTHER VERIFICATION.

One defect related to the Forgot Password functionality was documented in GitHub Issue #1. PIM permission testing was blocked because a restricted user account was unavailable.

Exploratory testing observations, selected regression test cases, test data, and requirements traceability were documented as part of the project.

The results reflect the behavior observed in the OrangeHRM public demo environment. Testing limitations and unverified areas are documented separately.

**Project Status:** Completed
