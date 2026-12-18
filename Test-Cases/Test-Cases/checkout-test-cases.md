---

## TC008 - Checkout with Empty Customer Information

**Test Objective:** Verify that the system validates required customer information.

**Preconditions:**
- User is logged in.
- Shopping cart contains Sauce Labs Backpack.
- User is on the Checkout Information page.

**Test Data:**
- First Name: Empty
- Last Name: Empty
- Zip Code: Empty

**Test Steps:**
1. Open the Checkout Information page.
2. Leave all fields empty.
3. Click Continue.

**Expected Result:**
The system should prevent the user from proceeding and display a validation error.

**Actual Result:**
The system displayed: "Error: First Name is required".

**Status:** PASS
