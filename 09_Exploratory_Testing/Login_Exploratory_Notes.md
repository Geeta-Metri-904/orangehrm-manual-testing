# Login – Exploratory Testing Notes

## Session Details

- **Module:** Login
- **Application:** OrangeHRM Open Source Demo
- **Application URL:** https://opensource-demo.orangehrmlive.com/web/index.php/auth/login
- **Testing Type:** Exploratory Testing
- **Focus Area:** Login page usability, validation and navigation
- **Session ID:** ET-001
- **Session Status:** Completed

## Observations

### OBS-LOGIN-001: Login Button Enabled with Empty Fields

**Observation:** The Login button remains enabled even when both Username and Password fields are empty.

**Verification:** Clicking Login displays required-field validation messages for both fields.

**Assessment:** The mandatory validation works. Whether the button should be disabled until both fields are entered is a design decision that needs confirmation.

**Classification:** Usability observation – not a confirmed defect.

### OBS-LOGIN-002: Mandatory Field Indicators Not Visible

**Observation:** No mandatory field indicators, such as an asterisk (*), are displayed next to the Username and Password labels.

**Assessment:** The fields are validated as mandatory when submitted empty, but their mandatory status is not visually indicated.

**Classification:** UI/usability observation – confirm the design requirement before reporting as a defect.

### OBS-LOGIN-003: Password Visibility Option Not Available

**Observation:** The Password field masks the entered characters, but no visibility option is available to show or hide the password.

**Assessment:** Users cannot visually verify the entered password before submitting the login form.

**Classification:** Usability enhancement – not a confirmed functional defect.

### OBS-LOGIN-004: Browser Back Navigation After Logout

**Observation:** After logout, clicking the browser Back button displays the previously visited page. However, attempting to access a page or perform an action redirects the user to the Login page.

**Assessment:** Further verification is required to confirm whether any protected information remains accessible after logout.

**Classification:** Needs further verification.

## Summary

| Observation ID | Description | Classification |
|---|---|---|
| OBS-LOGIN-001 | Login button enabled with empty fields | Usability observation |
| OBS-LOGIN-002 | Mandatory indicators not visible | UI/usability observation |
| OBS-LOGIN-003 | Password visibility option not available | Usability enhancement |
| OBS-LOGIN-004 | Previous page displayed after logout | Needs further verification |

