---

## TC011 - Checkout with Non-Numeric Postal Code

**Test Objective:** Check how the system handles a Postal Code containing non-numeric characters.

**Preconditions:**
- User is logged in.
- Shopping cart contains Sauce Labs Backpack.

**Test Data:**
- First Name: Test
- Last Name: User
- Postal Code: ABCXYZ

**Test Steps:**
1. Open Checkout Information.
2. Enter valid First Name and Last Name.
3. Enter ABCXYZ as the Postal Code.
4. Click Continue.
5. Observe the result.

**Expected Result:**
The system should validate the Postal Code according to the application's defined format requirements.

**Actual Result:**
The system accepted ABCXYZ and allowed the user to continue.

**Status:** PASS (Input Accepted)

**Note:** Further validation requirements are needed to determine whether accepting alphabetic characters is a defect.
