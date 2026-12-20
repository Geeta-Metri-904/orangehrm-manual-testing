# Test Summary Report – OrangeHRM

## 1. Project Overview

This project focuses on end-to-end manual testing of the OrangeHRM application.

Testing includes Login, PIM, Admin, Leave, and Recruitment modules.

**Application:** OrangeHRM Open Source Demo  
**Testing Type:** Manual Testing  
**Environment:** Public Demo  
**Execution date:** Sunday, 13 December 2026  
**Operating system:** Windows  
**Project Status:** Execution documented; outstanding items remain.

## 2. Testing Scope

The project covers:

- Functional testing
- Positive and negative testing
- UI testing
- End-to-end testing
- Exploratory testing
- Regression testing

## 3. Test Execution Summary

The following results reflect the recorded status of all 92 documented test cases. The results include passed, failed, blocked, and further-verification cases.

| Module | Total | PASS | FAIL | BLOCKED | NEEDS FURTHER VERIFICATION | NOT RUN |
|---|---:|---:|---:|---:|---:|---:|
| Login | 13 | 11 | 1 | 0 | 1 | 0 |
| PIM | 13 | 12 | 0 | 1 | 0 | 0 |
| Admin | 18 | 18 | 0 | 0 | 0 | 0 |
| Leave | 30 | 30 | 0 | 0 | 0 | 0 |
| Recruitment | 18 | 18 | 0 | 0 | 0 | 0 |
| **Total** | **92** | **89** | **1** | **1** | **1** | **0** |

## 4. PIM Testing Summary

A total of 13 PIM test cases have recorded statuses.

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

Manual testing was performed for the Login, PIM, Admin, Leave, and Recruitment modules of the OrangeHRM application.

A total of 92 test cases have recorded execution statuses:

- 89 test cases passed.
- 1 test case failed.
- 1 test case was blocked due to an access limitation.
- 1 test case requires further verification.
- 0 test cases remain not run.

One issue related to the Forgot Password functionality was documented in GitHub Issue #1. PIM permission testing was blocked because a separate restricted user account was unavailable. Browser Back navigation after logout requires further verification.

Exploratory testing observations, a selected regression suite, test data, requirements traceability, and supporting screenshots are documented in the repository.

The results reflect the behavior observed in the public OrangeHRM demo environment. The documented outstanding items should be considered when interpreting the test results.

**Project Status:** Execution documented; outstanding items remain.
