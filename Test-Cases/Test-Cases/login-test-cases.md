---

## TC002 - Login with Invalid Credentials

**Test Objective:** Verify that the system prevents users from logging in with invalid credentials.

**Preconditions:** The user is on the SauceDemo login page.

**Test Data:**
- Username: standard_user
- Password: invalid_password

**Test Steps:**
1. Open https://www.saucedemo.com/
2. Enter the username: standard_user.
3. Enter an incorrect password.
4. Click the Login button.

**Expected Result:**
The system should prevent login and display an appropriate error message.

**Actual Result:**
The system displayed: "Username and password do not match any user in this service."

**Status:** PASS
