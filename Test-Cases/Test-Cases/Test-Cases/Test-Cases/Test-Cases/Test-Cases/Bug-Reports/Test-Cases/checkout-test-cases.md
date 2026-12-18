---

## TC007 - Checkout with Valid Product

**Test Objective:** Verify that a user can proceed to checkout with a valid product.

**Preconditions:**
- User is logged in.
- Shopping cart contains Sauce Labs Backpack.

**Test Data:**
- First Name: Test
- Last Name: User
- Zip Code: 12345

**Test Steps:**
1. Add Sauce Labs Backpack to the cart.
2. Open the shopping cart.
3. Click Checkout.
4. Enter valid customer information.
5. Click Continue.
6. Review the Checkout Overview page.

**Expected Result:**
- The selected product should appear in the overview.
- The product price should be displayed correctly.
- Subtotal, tax, and total should be calculated correctly.

**Actual Result:**
The product appeared in the overview, and the displayed price and tax calculations were correct.

**Status:** PASS
