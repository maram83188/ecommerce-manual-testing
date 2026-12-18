# Bug Reports

## BUG-001 - Checkout Allows Order with Empty Cart

**Bug ID:** BUG-001

**Title:** System allows users to complete checkout with an empty shopping cart.

**Project:** SauceDemo

**Module:** Checkout

**Severity:** High

**Priority:** High

**Environment:** Web Browser

**Preconditions:**
- User is logged in.
- Shopping cart is empty.

**Steps to Reproduce:**
1. Open the shopping cart.
2. Make sure there are no products.
3. Click Checkout.
4. Enter valid customer information.
5. Click Continue.
6. Click Finish.

**Expected Result:**
The system should prevent users from completing an order when the cart is empty.

**Actual Result:**
The system completed the checkout process and displayed an order confirmation message.

**Status:** Open

**Related Test Case:** TC006
