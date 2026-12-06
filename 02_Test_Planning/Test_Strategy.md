# Test Strategy – OrangeHRM

## 1. Introduction

This document describes the overall testing strategy for the OrangeHRM manual testing project.

The strategy defines the testing types, coverage, execution approach, and defect reporting process used to validate the application's important HR workflows.

## 2. Testing Types

The following testing types will be performed:

| Testing Type | Description |
|---|---|
| Functional Testing | Verify that application features work according to expected behavior |
| Positive Testing | Verify functionality using valid inputs |
| Negative Testing | Verify behavior using invalid or missing inputs |
| UI Testing | Verify page elements, labels, buttons, fields, and navigation |
| Integration Testing | Verify workflows involving multiple related modules |
| End-to-End Testing | Validate complete user workflows across the application |
| Exploratory Testing | Explore application behavior without depending only on predefined test cases |
| Regression Testing | Verify that existing functionality continues to work after changes |

## 3. Module-wise Testing Strategy

### Login

- Verify login with valid credentials.
- Verify login with invalid credentials.
- Check mandatory field validations.
- Verify logout functionality.
- Verify navigation after successful login.

### PIM

- Verify employee listing and employee details.
- Create employees using valid and invalid inputs.
- Verify mandatory field validations.
- Search employees using name and employee ID.
- Update employee information.
- Verify updated information is retained.
- Check pagination and available employee actions.
- Verify access restrictions where suitable test accounts are available.

### Admin

- Verify user listing and search functionality.
- Create users with valid details.
- Verify mandatory field validations.
- Check available user roles and statuses.
- Verify user details and update functionality.
- Verify role-based access where suitable accounts are available.

### Leave

- Verify leave application functionality.
- Check leave type and date selection.
- Verify leave list and application status.
- Check leave approval or rejection workflows where access is available.
- Verify leave balance information where applicable.

### Recruitment

- Verify candidate listing and search.
- Add candidates with valid details.
- Check mandatory field validations.
- Verify candidate details and updates.
- Check recruitment status changes and available actions.

## 4. Test Design Techniques

The following test design techniques will be used where applicable:

1. **Equivalence Partitioning:** Divide input data into valid and invalid groups.
2. **Boundary Value Analysis:** Verify minimum, maximum, and boundary input values.
3. **Decision Table Testing:** Validate combinations of conditions and expected outcomes.
4. **State Transition Testing:** Verify application behavior when a record changes from one status to another.
5. **Use Case Testing:** Validate complete user workflows.
6. **Error Guessing:** Explore areas where defects are more likely based on application behavior.

## 5. Test Execution Approach

- Review the functionality before preparing test cases.
- Prepare test scenarios for each module.
- Create detailed test cases with preconditions, steps, and expected results.
- Prepare the required test data.
- Execute test cases against the application.
- Record actual results and execution status.
- Capture screenshots for important execution results.
- Report reproducible defects.
- Re-test fixes when available.
- Perform regression testing on impacted functionality.

## 6. Defect Management Strategy

Defects identified during testing will be documented with clear reproduction steps and supporting evidence.

Severity will indicate the impact of the defect on application functionality.

Priority will indicate how urgently the defect should be addressed.

Defect status will be updated based on the observed testing lifecycle.

No defect will be reported without a reproducible observation or sufficient supporting details.

## 7. Regression Testing Strategy

Regression testing will focus on important application workflows, including:

- Login and logout
- Employee creation and update
- Employee search
- User management
- Leave application and status updates
- Candidate creation and updates

The regression suite will be maintained in `10_Regression_Testing/Regression_Suite.md`.

## 8. Test Completion

Testing completion will be evaluated based on:

- Planned test coverage
- Test execution status
- Defects identified
- Blocked test cases
- Outstanding limitations
- Regression results

The final testing outcome will be documented in the Test Summary Report.

## 9. Assumptions and Limitations

- Testing will be performed on the publicly available OrangeHRM demo.
- Application features may vary based on available demo access.
- Some role-based scenarios may require additional user accounts.
- Shared demo data may change or reset.
- Performance, security, and API testing are outside the scope of this project.