# Regression Test Suite – OrangeHRM

## 1. Introduction

This document contains the regression test cases selected for the OrangeHRM application.

The regression suite covers important workflows across Login, PIM, Admin, Leave, and Recruitment modules to verify that existing functionality continues to work after application changes.

## 2. Selected Regression Test Cases

The following test cases are selected for the initial regression suite.

| Regression ID | Module | Test Case ID | Test Scenario | Priority |
|---|---|---|---|---|
| REG-001 | Login | TC-LOGIN-002 | Login with valid credentials | High |
| REG-002 | Login | TC-LOGIN-012 | Logout functionality | High |
| REG-003 | Login | TC-LOGIN-006 | Mandatory username validation | Medium |
| REG-004 | PIM | TC_PIM_001 | Employee list display | High |
| REG-005 | PIM | TC_PIM_002 | Employee creation | High |
| REG-006 | PIM | TC_PIM_004 | Employee search by name | High |
| REG-007 | PIM | TC_PIM_005 | Employee search by ID | Medium |
| REG-008 | PIM | TC_PIM_008 | Employee information update | High |
| REG-009 | PIM | TC_PIM_009 | Verify updated information | High |
| REG-010 | PIM | TC_PIM_011 | Employee list pagination | Medium |
| REG-011 | Admin | TC-ADMIN-002 | System Users page | High |
| REG-012 | Admin | TC-ADMIN-008 | User creation | High |
| REG-013 | Admin | TC-ADMIN-014 | User information update | High |
| REG-014 | Leave | TC-LEAVE-020 | Employee leave application with valid details | High |
| REG-015 | Leave | TC-LEAVE-026 | Verify submitted leave application status | High |
| REG-016 | Leave | TC-LEAVE-016 | Verify approval of employee leave application | High |
| REG-017 | Recruitment | TC-REC-007 | Candidate creation | High |
| REG-018 | Recruitment | TC-REC-012 | Candidate details | Medium |
| REG-019 | Recruitment | TC-REC-013 | Candidate information update | High |
| REG-020 | Recruitment | TC-REC-014 | Candidate status change | High |

## 3. Regression Execution

Regression testing should be performed when:

- A defect fix affects existing functionality.
- A change is made to an important application workflow.
- Related functionality is modified.
- An important integration workflow needs re-verification.

## 4. Regression Execution Results

| Regression ID | Test Case ID | Execution Date | Status | Remarks |
|---|---|---|---|---|
| REG-001 | TC-LOGIN-002 | 11-12-2026 | PASS | — |
| REG-002 | TC-LOGIN-012 | 11-12-2026 | PASS | — |
| REG-003 | TC-LOGIN-006 | 11-12-2026 | PASS | — |
| REG-004 | TC_PIM_001 | 11-12-2026 | PASS | — |
| REG-005 | TC_PIM_002 | 11-12-2026 | PASS | — |
| REG-006 | TC_PIM_004 | 11-12-2026 | PASS | — |
| REG-007 | TC_PIM_005 | 11-12-2026 | PASS | — |
| REG-008 | TC_PIM_008 | 11-12-2026 | PASS | — |
| REG-009 | TC_PIM_009 | 11-12-2026 | PASS | — |
| REG-010 | TC_PIM_011 | 11-12-2026 | PASS | — |
| REG-011 | TC-ADMIN-002 | 11-12-2026 | PASS | — |
| REG-012 | TC-ADMIN-008 | 11-12-2026 | PASS | — |
| REG-013 | TC-ADMIN-014 | 11-12-2026 | PASS | — |
| REG-014 | TC-LEAVE-020 | 11-12-2026 | PASS | — |
| REG-015 | TC-LEAVE-026 | 11-12-2026 | PASS | — |
| REG-016 | TC-LEAVE-016 | 11-12-2026 | PASS | — |
| REG-017 | TC-REC-007 | 11-12-2026 | PASS | — |
| REG-018 | TC-REC-012 | 11-12-2026 | PASS | — |
| REG-019 | TC-REC-013 | 11-12-2026 | PASS | — |
| REG-020 | TC-REC-014 | 11-12-2026 | PASS | — |

## 5. Regression Summary

| Status | Count |
|---|---:|
| PASS | 20 |
| FAIL | 0 |
| BLOCKED | 0 |
| NOT RUN | 0 |
| Total | 20 |

