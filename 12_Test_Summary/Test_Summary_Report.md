# Test Summary Report – OrangeHRM

## 1. Project Overview

This project focuses on end-to-end manual testing of the OrangeHRM application.

Testing includes Login, PIM, Admin, Leave, and Recruitment modules.

**Application:** OrangeHRM Open Source Demo  
**Testing Type:** Manual Testing  
**Environment:** Public Demo  
**Project Status:** In Progress

## 2. Testing Scope

The project covers:

- Functional testing
- Positive and negative testing
- UI testing
- End-to-end testing
- Exploratory testing
- Regression testing

## 3. Test Execution Summary

The following results reflect the current recorded execution status.

| Module |  Total |   PASS |  FAIL | BLOCKED | NOT RUN | NEEDS FURTHER VERIFICATION |
|---|-------:|-------:|------:|--------:|--------:|---------------------------:|
| Login |     13 |     11 |     1 |       0 |       0 |                          1 |
| PIM |     13 |     11 |     0 |       1 |       0 |                          0 |
| Admin |     18 |     17 |     0 |       0 |       0 |                          0 |
| Leave |     30 |     30 |     0 |       0 |       0 |                          0 |
| Recruitment |     18 |     18 |     0 |       0 |       0 |                          0 |
| **Total** | **92** | **89** | **1** |   **1** |   **0** |                      **1** |

## 4. PIM Testing Summary

PIM testing has been performed using 12 detailed test cases.

- 11 test cases passed.
- 1 test case was blocked because a restricted user account was unavailable.
- No failed test cases were recorded.

## 5. Defect Summary

No defects have been recorded in the current execution report.

This does not indicate that the application is defect-free. Defects will be added if reproducible issues are identified during further testing.

## 6. Testing Limitations

- Testing is performed on a publicly available demo environment.
- Demo records may be reset or modified by other users.
- Some role-based scenarios require additional accounts.
- Some functionality may not be available with the demo account.
- Performance, security, and API testing are outside the project scope.

## 7. Pending Activities

- Execute Login test cases.
- Execute Admin test cases.
- Execute Leave test cases.
- Execute Recruitment test cases.
- Complete blocked permission testing if a suitable account becomes available.
- Perform exploratory testing.
- Execute regression testing.
- Update test evidence and final execution results.

## 8. Conclusion

The project has completed initial test design and PIM test execution.

Testing of the remaining modules is pending. The final test summary will be updated after the planned execution activities are completed.

**Report Status:** In Progress