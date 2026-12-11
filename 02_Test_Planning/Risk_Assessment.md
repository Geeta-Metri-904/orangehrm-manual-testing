# Risk Assessment – OrangeHRM

## 1. Introduction

This document identifies the risks and limitations that could affect testing of the OrangeHRM application.

The risks were evaluated based on their probability and impact. Mitigation actions were considered to reduce their effect on test coverage and execution.

## 2. Risk Assessment Criteria

### Probability

| Level | Description |
|---|---|
| High | Risk is likely to occur |
| Medium | Risk may occur |
| Low | Risk is unlikely to occur |

### Impact

| Level | Description |
|---|---|
| High | Major impact on testing activities |
| Medium | Partial impact on testing activities |
| Low | Minor impact on testing activities |

## 3. Identified Risks

| Risk ID | Risk Description | Probability | Impact | Mitigation / Handling | Status |
|---|---|---|---|---|---|
| RISK-001 | Public demo application may become unavailable | Medium | High | Testing activities were performed when the application was accessible. | Environment limitation |
| RISK-002 | Demo data may be reset periodically | High | Medium | Test data was maintained separately and synthetic records were used. | Environment limitation |
| RISK-003 | Other users may modify shared demo records | High | Medium | Unique synthetic test data was used where possible. | Environment limitation |
| RISK-004 | Required user roles may not be available | Medium | High | Access limitations were documented and the affected PIM permission test case was marked BLOCKED. | Observed |
| RISK-005 | Application functionality may change | Medium | Medium | Application behavior was checked during execution and observed results were documented. | Potential risk |
| RISK-006 | Test data may become inconsistent between documents | Medium | Medium | Test data and execution documents were maintained with consistent references. | Mitigated |
| RISK-007 | Screenshots or execution evidence may be missed | Medium | Medium | Relevant execution evidence was captured and organized by module. | Mitigated |
| RISK-008 | Limited testing time may affect module coverage | Medium | Medium | Important business workflows were prioritized and execution limitations were documented. | Mitigated |

## 4. Risk Mitigation Approach

The following actions were followed during the project:

- Checked application availability before test execution.
- Maintained separate test data documentation.
- Used synthetic records for test execution.
- Avoided modifying unrelated shared demo records.
- Recorded access and environment limitations.
- Prioritized important business workflows.
- Captured relevant evidence during execution.
- Documented blocked and not-run test cases.
- Recorded cases requiring further verification.

## 5. Risk Monitoring and Issue Tracking

Risks and issues identified during testing were documented in the relevant project files.

The following situations were considered:

- Application availability affected test execution.
- Test data was subject to changes in the shared demo environment.
- Required functionality could be unavailable because of user permissions.
- Application behavior could change.
- Some test cases could not be completed and required a BLOCKED status.
- Some observed behavior required additional validation and was marked NEEDS FURTHER VERIFICATION.
- Failed test cases were recorded as FAIL and their associated issues were documented where applicable.

Identified defects and supporting details are maintained under `08_Bug_Reports/`. Execution limitations and outstanding verification items are recorded in `07_Test_Execution/Test_Execution_Report.md`.

## 6. Conclusion

The main risks associated with using a public demo environment were considered during test execution.

Access limitations, shared test data, and application behavior were taken into account while evaluating the results.

The project was completed with execution outcomes, identified issues, and testing limitations documented in the relevant project files.