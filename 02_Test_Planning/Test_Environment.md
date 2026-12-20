# Test Environment – OrangeHRM

## 1. Environment Overview

Testing was performed using the publicly available OrangeHRM Open Source Demo application.

The environment details are documented to provide context for the test execution results and their limitations.

**Manual execution date:** Sunday, 13 December 2026

## 2. Application Details

| Item | Details |
|---|---|
| Application Name | OrangeHRM |
| Application Type | Web Application |
| Application URL | https://opensource-demo.orangehrmlive.com/ |
| Environment | Public Demo |
| Application Version | Exact version not confirmed |
| Testing Type | Manual Testing |

## 3. Hardware and Software Details

| Item | Details |
|---|--|
| Operating System | Windows |
| Browser | Google Chrome |
| Browser Version | 158.0.8127.108 (Official Build) (64-bit) |
| Device | Laptop |
| Network | Internet connection |
| Testing Tool | Web Browser |

## 4. Test Access

- The application was accessed through the public demo URL.
- Login credentials provided by the OrangeHRM demo were used.
- Module access was checked before executing the relevant test cases.
- Available application roles and permissions were used for role-related testing.

**Note:** Login credentials were not stored in this repository.

## 5. Test Data Environment

- Synthetic employee, user, leave, and candidate details were used.
- Unique names and identifiers were used when creating records.
- Test data was documented in `06_Test_Data/Test_Data.md`.
- Personal and confidential information was avoided.
- Existing shared demo records were not intentionally modified unless required by a test scenario.

## 6. Browser and Compatibility Testing

Google Chrome was used as the primary browser.

The following basic UI checks were included:

- Page loading and navigation
- Field visibility and usability
- Button and link functionality
- Form submission
- Display of validation messages
- Layout consistency

Cross-browser compatibility testing was not included in the completed project.

## 7. Environment Limitations

The following limitations applied to the test environment:

- The public demo environment could become temporarily unavailable.
- Demo data could be reset periodically.
- Other users could modify shared records.
- Some user roles and permissions were not available.
- Application features could change without notice.
- The exact OrangeHRM application version was not confirmed. The Chrome browser version used during testing is recorded above.
- Restricted-account access was unavailable for the PIM permission test case.

## 8. Environment Readiness Summary

| Check | Result |
|---|---|
| Application URL accessibility | Verified during test execution |
| Login access | Verified |
| Required module access | Verified for the modules tested |
| Test data availability | Synthetic test data prepared and used |
| Browser availability | Google Chrome used |
| Evidence capture | Relevant screenshots documented |
| Restricted PIM account access | Not available |

## 9. Environment Conclusion

The public OrangeHRM demo environment was used to execute the planned manual test cases.

The environment supported testing of the selected modules. However, restricted user access and the limitations of a shared public demo affected some scenarios.

These limitations were considered while recording the final test execution results.