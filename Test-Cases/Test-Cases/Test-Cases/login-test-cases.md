---

## TC003 - Login with Empty Fields

**Test Objective:** Verify that the system prevents login when the username and password fields are empty.

**Preconditions:** The user is on the SauceDemo login page.

**Test Data:**
- Username: Empty
- Password: Empty

**Test Steps:**
1. Open https://www.saucedemo.com/
2. Leave the username field empty.
3. Leave the password field empty.
4. Click the Login button.

**Expected Result:**
The system should prevent login and display a validation message requesting the username.

**Actual Result:**
The system displayed: "Epic sadface: Username is required"

**Status:** PASS
