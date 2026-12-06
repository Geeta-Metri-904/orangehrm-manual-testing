# Recruitment – Test Scenarios

## Module Overview

The Recruitment module supports candidate management and recruitment activities, including candidate creation, searching, reviewing candidate details, and managing candidate status.

## Test Scenarios

| Scenario ID | Test Scenario | Expected Result |
|---|---|---|
| TS-REC-001 | Verify that the Recruitment module is accessible to an authorized user | Recruitment module should be displayed |
| TS-REC-002 | Verify the Candidates page | Candidate list and available search fields should be displayed |
| TS-REC-003 | Verify candidate search using a valid candidate name | Matching candidate record should be displayed |
| TS-REC-004 | Verify candidate search using an invalid candidate name | No matching candidate record should be displayed |
| TS-REC-005 | Verify candidate search using available vacancy filters | Matching candidate records should be displayed |
| TS-REC-006 | Verify candidate search using available status filters | Matching candidate records should be displayed |
| TS-REC-007 | Verify adding a candidate with valid details | Candidate should be created successfully |
| TS-REC-008 | Verify mandatory field validations while adding a candidate | Required field validations should be displayed |
| TS-REC-009 | Verify candidate creation with an invalid email address | Invalid email should be rejected or appropriate validation should be displayed |
| TS-REC-010 | Verify candidate creation with an invalid contact number | Invalid contact number should be rejected where validation is supported |
| TS-REC-011 | Verify attaching a resume during candidate creation | Resume should be uploaded successfully when a valid file is provided |
| TS-REC-012 | Verify candidate details after creation | Saved candidate information should be displayed correctly |
| TS-REC-013 | Verify updating candidate information | Updated candidate information should be saved |
| TS-REC-014 | Verify changing candidate hiring status | Candidate status should be updated successfully |
| TS-REC-015 | Verify adding notes to a candidate record where available | Notes should be saved and displayed |
| TS-REC-016 | Verify candidate records after updating their status | Updated status should be reflected in the candidate list |
| TS-REC-017 | Verify available candidate actions | Available actions should work as expected |
| TS-REC-018 | Verify pagination in the candidate list | Candidate list should navigate between available pages |

