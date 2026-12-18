# Checkout Test Cases

## TC006 - Checkout with Empty Cart

**Test Objective:** Verify that the system prevents users from completing checkout when the shopping cart is empty.

**Preconditions:**
- The user is logged in.
- The shopping cart is empty.

**Test Steps:**
1. Open the shopping cart.
2. Verify that the cart is empty.
3. Click Checkout.
4. Enter valid customer information.
5. Click Continue.
6. Click Finish.

**Expected Result:**
The system should prevent the user from completing an order with an empty shopping cart.

**Actual Result:**
The system allowed the checkout process to continue and displayed an order confirmation message despite the empty cart.

**Status:** FAIL

**Note:** Potential defect identified: The system allows an order to be completed with no products in the cart.
