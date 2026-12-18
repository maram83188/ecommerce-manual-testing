---

## TC012 - Checkout with Special Characters in Customer Name

**Test Objective:** Check how the checkout form handles special characters in customer names.

**Preconditions:**
- User is logged in.
- Shopping cart contains Sauce Labs Backpack.

**Test Data:**
- First Name: @@@
- Last Name: ###
- Postal Code: 12345

**Test Steps:**
1. Open the Checkout Information page.
2. Enter @@@ in First Name.
3. Enter ### in Last Name.
4. Enter 12345 in Postal Code.
5. Click Continue.

**Expected Result:**
The system should validate customer names according to the application's input requirements.

**Actual Result:**
The system accepted the special characters and allowed the user to continue.

**Status:** PASS (Input Accepted)

**Note:** Further requirements are needed to determine whether this behavior is a defect.
