# Defect Log

## Overview

This file maintains a summary of defects identified during manual testing of the OrangeHRM application.

Detailed defect reports are tracked through GitHub Issues. Each defect is assigned a unique Defect ID and linked to its corresponding GitHub Issue.

## Defect Summary

| Defect ID | Module | Defect Title | Severity | Priority | Status | Test Case | GitHub Issue |
|---|---|---|---|---|---|---|---|
| BUG-LOGIN-001 | Login | Password reset request fails to send reset link | Pending investigation | Pending investigation | Open | TC-LOGIN-011 | https://github.com/Geeta-Metri-904/orangehrm-manual-testing/issues/1 |

**Note:** The password reset failure was observed in the public demo environment. The cause has not yet been confirmed. Severity and priority have therefore not been assigned. They should be assessed after confirming whether the behavior is reproducible outside the demo environment and understanding its impact.

## Defect Status Definitions

| Status | Meaning |
|---|---|
| Open | Defect has been reported and is awaiting investigation. |
| In Progress | Defect is being investigated or fixed. |
| Fixed | A fix has been provided and is awaiting QA verification. |
| Retest Passed | The issue was retested and is working as expected. |
| Reopened | The issue still occurs after the fix. |
| Closed | Defect verification is complete and the issue is closed. |
| Rejected | The reported behavior is not considered a defect. |

## Severity Definitions

| Severity | Meaning |
|---|---|
| Critical | Application or a critical business function is unavailable. |
| High | Major functionality is affected. |
| Medium | Functionality is affected, but a workaround may be available. |
| Low | Minor functional or UI issue. |

## Priority Definitions

| Priority | Meaning |
|---|---|
| High | Requires immediate attention. |
| Medium | Should be addressed in the planned release or fix cycle. |
| Low | Can be addressed later. |
