Login Page – Manual Testing

Project Overview

This project focuses on testing the login functionality of a web application through manual testing.

Testing Objectives

- Verify login functionality.
- Validate username and password fields.
- Identify input validation issues.
- Verify error messages.
- Ensure successful and unsuccessful login behavior.

Test Cases

Test Case ID| Test Scenario| Test Steps| Expected Result
TC_001| Valid Login| Enter valid username and password. Click Login.| User should log in successfully.
TC_002| Invalid Username| Enter invalid username and valid password.| Error message should be displayed.
TC_003| Invalid Password| Enter valid username and invalid password.| Login should fail.
TC_004| Empty Fields| Leave both fields empty and click Login.| Required field validation should appear.
TC_005| Empty Username| Leave username empty and enter password.| Username validation should appear.
TC_006| Empty Password| Enter username and leave password empty.| Password validation should appear.
TC_007| Password Masking| Enter a password in the password field.| Password should be masked.
TC_008| Login Button| Click Login without entering credentials.| Appropriate validation should appear.
TC_009| Forgot Password| Click Forgot Password.| Password recovery page should open.
TC_010| Input Field Validation| Enter special characters in input fields.| Application should handle input correctly.

Testing Type

- Functional Testing
- Negative Testing
- UI Testing
- Validation Testing

Project Status

Test cases documented. Execution pending.

---

Note: These are sample test cases for practice purposes.
