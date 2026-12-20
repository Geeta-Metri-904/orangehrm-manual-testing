# Testing decisions and findings

## Scope

The 13 December 2026 manual run covered Login, PIM, Admin, Leave and Recruitment on Windows using Chrome. See the [execution report](../07_Test_Execution/Test_Execution_Report.md) for recorded results.

## Password reset observation

**Case** · TC-LOGIN-011  
**Observed** · The demo displayed an error when the reset request was submitted.  
**Evidence** · [Screenshot](../13_Evidence/Login/TC-LOGIN-011_Forgot_Password_Failure.png) · [Issue #1](https://github.com/Geeta-Metri-904/orangehrm-manual-testing/issues/1)

The account used was not confirmed to exist. The cause remains unconfirmed, and the public demo's email configuration may affect the result. A follow-up should use a known test account in an environment with configured email delivery. Record the result and update the issue after verification.

## Restricted account coverage

**Case** · TC_PIM_012  
**Status** · Blocked

A separate restricted account was unavailable. Complete this case when an authorized test account with the required role is available. Compare the available operations against the expected role permissions.

## Browser navigation after logout

**Case** · TC-LOGIN-013  
**Status** · Needs further verification

The browser Back action displayed a previously visited page. Subsequent navigation or actions redirected to Login. A follow-up should record what is displayed and whether the application accepts subsequent actions. Keep the status open until the behavior is confirmed.

## Coverage and reporting

The run records 89 passes, one failure, one blocked case and one case requiring verification. Representative screenshots are linked in the [evidence index](../13_Evidence/README.md). The [traceability matrix](../11_Traceability_Matrix/RTM.md) maps requirements to cases, and the [regression suite](../10_Regression_Testing/Regression_Suite.md) identifies selected repeat checks.
