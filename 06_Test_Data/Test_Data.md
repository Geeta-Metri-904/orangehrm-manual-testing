# Test Data – OrangeHRM

## 1. Introduction

This document maintains the sample test data required for executing OrangeHRM manual test cases.

Only synthetic test data should be used.

## 2. Login Test Data

| Data ID | Username | Password | Purpose |
|---|---|---|---|
| TD-LOGIN-001 | Admin | Official demo password | Valid login |
| TD-LOGIN-002 | InvalidUser_QA_001 | Official demo password | Invalid username |
| TD-LOGIN-003 | Admin | InvalidPassword123 | Invalid password |
| TD-LOGIN-004 | Empty | Empty | Mandatory validation |
| TD-LOGIN-005 | Geeta | Not applicable | Username entered during the Forgot Password test (TC-LOGIN-011) |

**Notes:**
- Use credentials supplied by the public demo. Do not commit passwords or credentials to GitHub.
- `InvalidUser_QA_001` is synthetic data used for invalid-login tests.
- `Geeta` is the username entered during TC-LOGIN-011 and recorded in GitHub Issue #1. The test case and issue do not establish that a new account was created or that this username belonged to an active account.

## 3. PIM Test Data

| Data ID | Test Data | Purpose |
|---|---|---|
| TD-PIM-001 | Geeta QA Tester | Employee creation and search |
| TD-PIM-002 | Employee ID assigned during creation | Search by employee ID |
| TD-PIM-003 | NoRecordXYZ | Search with no matching employee |
| TD-PIM-004 | QAUpdated | Employee update |
| TD-PIM-005 | Geeta Cancel Test | Cancel employee creation |

## 4. Admin Test Data

| Data ID | Test Data | Purpose |
|---|---|---|
| TD-ADMIN-001 | Unique synthetic username | User creation |
| TD-ADMIN-002 | NoUserXYZ123 | Search with no matching user |
| TD-ADMIN-003 | Existing demo username | Duplicate username validation |
| TD-ADMIN-004 | Available user role | Role selection |
| TD-ADMIN-005 | Available user status | Status selection |
| TD-ADMIN-006 | Valid synthetic employee | Employee selection during user creation |

## 5. Leave Test Data

| Data ID | Test Data | Purpose |
|---|---|---|
| TD-LEAVE-001 | Available leave type | Leave application |
| TD-LEAVE-002 | Valid future date range | Valid leave application |
| TD-LEAVE-003 | Start date later than end date | Invalid date range |
| TD-LEAVE-004 | Empty leave type | Mandatory validation |
| TD-LEAVE-005 | Date range exceeding available balance | Leave balance validation |
| TD-LEAVE-006 | Pending test leave application | Approval and rejection |

Use only leave types and balances available in the demo.

## 6. Recruitment Test Data

| Data ID | Test Data | Purpose |
|---|---|---|
| TD-REC-001 | Geeta Candidate | Candidate creation |
| TD-REC-002 | geeta.candidate@example.com | Valid email format |
| TD-REC-003 | candidate@invalid | Invalid email format |
| TD-REC-004 | NoCandidateXYZ123 | Candidate search |
| TD-REC-005 | Synthetic contact number | Contact validation |
| TD-REC-006 | Synthetic resume document | Resume upload |
| TD-REC-007 | Sample candidate note | Notes functionality |

