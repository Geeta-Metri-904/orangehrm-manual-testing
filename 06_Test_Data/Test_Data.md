# PIM – Test Data

## 1. Test Data Guidelines

- Use synthetic employee information only.
- Use a unique prefix to identify records created for this project.
- Do not modify existing demo employee records.
- Do not use real personal information.
- Record generated employee IDs after successful creation.

## 2. Sample Test Data

| Field | Sample Value |
|---|---|
| First Name | QA |
| Middle Name | Test |
| Last Name | Employee |
| Employee ID | Unique ID, if manually supported |
| Updated Middle Name | QAUpdated |
| Search Name | QA Test Employee |
| Invalid Search | QA_NoRecord_999 |

## 3. Test Data Usage

| Test Case | Data Usage |
|---|---|
| TC_PIM_002 | Create a synthetic employee |
| TC_PIM_003 | Empty mandatory fields |
| TC_PIM_004 | Search by employee name |
| TC_PIM_005 | Search by employee ID |
| TC_PIM_006 | Search using non-matching data |
| TC_PIM_008 | Update tester-created employee |
| TC_PIM_009 | Verify saved employee information |
| TC_PIM_010 | Cancel employee creation |

## 4. Data Cleanup

Only remove records created by the tester, and only if the demo permits safe cleanup. Existing shared records must not be modified or deleted.