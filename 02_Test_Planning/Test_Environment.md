# Test Environment – OrangeHRM

## 1. Environment Overview

Testing will be performed using the publicly available OrangeHRM Open Source Demo application.

The environment details will be maintained to ensure that test execution can be understood and reproduced.

## 2. Application Details

| Item | Details |
|---|---|
| Application Name | OrangeHRM |
| Application Type | Web Application |
| Application URL | https://opensource-demo.orangehrmlive.com/ |
| Environment | Public Demo |
| Application Version | Public demo version; exact version not confirmed |
| Testing Type | Manual Testing |

## 3. Hardware and Software Details

| Item | Details |
|---|---|
| Operating System | Windows |
| Browser | Google Chrome |
| Browser Version | Record the installed version during testing |
| Device | Desktop / Laptop |
| Network | Internet connection |
| Testing Tool | Web Browser |

## 4. Test Access

- Access the application through the public demo URL.
- Use the login credentials provided by the OrangeHRM demo.
- Verify that the required module is accessible before starting execution.
- Use available roles and permissions for role-based testing.

**Note:** Credentials will not be stored in this repository.

## 5. Test Data Environment

- Use synthetic employee, user, leave, and candidate details.
- Prefer unique names and identifiers when creating records.
- Maintain test data in `06_Test_Data/Test_Data.md`.
- Avoid using personal or confidential information.
- Do not modify or delete existing shared demo records unless they were created specifically for the test.

## 6. Browser and Compatibility Testing

The primary browser for this project is Google Chrome.

Basic UI checks may include:

- Page loading and navigation
- Field visibility and usability
- Button and link functionality
- Form submission
- Display of validation messages
- Layout consistency

Cross-browser testing may be considered if additional browsers are available.

## 7. Environment Limitations

- The public demo environment may be unavailable temporarily.
- Demo data may be reset periodically.
- Other users may modify shared records.
- Some user roles and permissions may not be available.
- Application features may change without notice.
- Exact application version information may not be available.

## 8. Environment Readiness Checklist

| Check | Status |
|---|---|
| Application URL is accessible | To Verify |
| Login is successful | To Verify |
| Required module is accessible | To Verify |
| Test data is available | To Verify |
| Browser is working | To Verify |
| Screenshots can be captured | To Verify |

Environment readiness should be verified before starting each testing session.