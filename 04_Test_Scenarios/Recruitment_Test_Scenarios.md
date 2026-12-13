# Recruitment – Test Scenarios

## Module Overview

The Recruitment module supports candidate management and recruitment activities, including candidate creation, searching, reviewing candidate details, and managing candidate status.

## Test Scenarios

| Scenario ID | Requirement ID | Test Scenario | Expected Result |
|---|---|---|---|
| TS-REC-001 | FR-REC-001 | Verify that the Recruitment module is accessible to an authorized user | Recruitment module should be displayed |
| TS-REC-002 | FR-REC-002 | Verify the Candidates page | Candidate list and available search fields should be displayed |
| TS-REC-003 | FR-REC-003 | Verify candidate search using a valid candidate name | Matching candidate record should be displayed |
| TS-REC-004 | FR-REC-003 | Verify candidate search using an invalid candidate name | No matching candidate record should be displayed |
| TS-REC-005 | FR-REC-004 | Verify candidate search using available vacancy filters | Candidate records matching the selected vacancy should be displayed |
| TS-REC-006 | FR-REC-004 | Verify candidate search using available status filters | Candidate records matching the selected status should be displayed |
| TS-REC-007 | FR-REC-005 | Verify adding a candidate with valid details | Candidate should be created successfully |
| TS-REC-008 | FR-REC-006 | Verify mandatory field validations while adding a candidate | Required field validations should be displayed and candidate creation should be prevented |
| TS-REC-009 | FR-REC-007 | Verify candidate creation with an invalid email address | Invalid email should be rejected with appropriate validation |
| TS-REC-010 | FR-REC-008 | Verify candidate creation with an invalid contact number | Invalid contact number should be rejected where validation is supported |
| TS-REC-011 | FR-REC-009 | Verify attaching a resume during candidate creation | Resume should be uploaded successfully and associated with the candidate record |
| TS-REC-012 | FR-REC-010 | Verify candidate details after creation | Saved candidate information should be displayed correctly |
| TS-REC-013 | FR-REC-011 | Verify updating candidate information | Updated candidate information should be saved and displayed correctly |
| TS-REC-014 | FR-REC-012 | Verify changing candidate hiring status | Candidate status should be updated according to the selected recruitment action |
| TS-REC-015 | FR-REC-013 | Verify adding notes to a candidate record | Notes should be saved and displayed in the candidate record |
| TS-REC-016 | FR-REC-014 | Verify candidate records after updating their status | Updated status should be reflected in the candidate list |
| TS-REC-017 | FR-REC-016 | Verify available candidate actions | Available actions should be displayed based on user permissions and candidate status |
| TS-REC-018 | FR-REC-015 | Verify pagination in the candidate list | Candidate list should navigate between available pages |

## Scenario Coverage

The scenarios cover Recruitment module access, candidate listing, search, filtering, creation, field validation, resume upload, candidate details, updates, status changes, notes, available actions, and pagination.

Detailed test cases are maintained in `05_Test_Cases/Recruitment_Test_Cases.md`.