# Risk Assessment – OrangeHRM

## 1. Introduction

This document identifies potential risks that may affect testing of the OrangeHRM application.

Each risk is evaluated based on its likelihood and impact. Mitigation actions are defined to reduce the effect of these risks on testing activities.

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

| Risk ID | Risk Description | Probability | Impact | Mitigation |
|---|---|---|---|---|
| RISK-001 | Public demo application may become unavailable | Medium | High | Resume testing when the application becomes accessible |
| RISK-002 | Demo data may be reset periodically | High | Medium | Maintain test data separately and recreate required records |
| RISK-003 | Other users may modify shared demo records | High | Medium | Use unique synthetic test data and avoid existing records |
| RISK-004 | Required user roles may not be available | Medium | High | Document access limitations and mark related cases as Blocked |
| RISK-005 | Application functionality may change | Medium | Medium | Review the application before execution and update affected test cases |
| RISK-006 | Test data may become inconsistent between documents | Medium | Medium | Maintain common test data references and update documents consistently |
| RISK-007 | Some workflows may depend on unavailable permissions | Medium | High | Validate available workflows and document unsupported scenarios |
| RISK-008 | Screenshots or execution evidence may be missed | Medium | Medium | Capture evidence during execution and organize it by module |
| RISK-009 | Limited testing time may affect module coverage | Medium | Medium | Prioritize important business workflows and document remaining coverage |

## 4. Risk Mitigation Approach

The following actions will be followed:

- Check application availability before starting testing.
- Maintain separate test data documentation.
- Use unique synthetic records for test execution.
- Avoid modifying unrelated shared demo records.
- Record access and environment limitations.
- Prioritize critical business workflows.
- Capture evidence during test execution.
- Update test cases when application behavior changes.
- Clearly identify blocked and not-executed test cases.

## 5. Risk Monitoring

Risks will be reviewed during testing whenever:

- The application becomes unavailable.
- Test data is lost or changed.
- Required functionality cannot be accessed.
- Application behavior changes.
- Testing coverage is affected.

New risks identified during testing will be added to this document.

## 6. Conclusion

Risk assessment will help identify potential issues that could affect testing coverage, execution, and reporting.

The risks and mitigation actions will be reviewed throughout the OrangeHRM manual testing project.