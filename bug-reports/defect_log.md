# Defect Log: Week 5 Regression Testing

ShopEase Login & Checkout. This is a training exercise, so the defects are hypothetical.

## BUG-015: Account pages still open after logout

| Field | Value |
|---|---|
| Related test | TC-05 (FIX-01) |
| Severity | Critical |
| Priority | P1 |
| Status | Open |

**Precondition:** Registered user with at least one order.

**Steps to reproduce**

1. Log in.
2. Open My Orders.
3. Click Log out.
4. Press the browser Back button.
5. Refresh the page.

**Expected result:** User is sent to the login page. The old token is rejected.

**Actual result:** My Orders loads with the user’s order details.

**Possible root cause (not confirmed by code review):** The refresh logic may issue or keep a valid token after logout. Logout may not revoke it on the server.

## BUG-016: Discount stays after cart drops below coupon minimum

| Field | Value |
|---|---|
| Related test | TC-10 (FIX-03) |
| Severity | High |
| Priority | P1 |
| Status | Open |

**Precondition:** Cart has two items priced $30.00 each. The coupon gives 10% off orders of $50 or more.

**Steps to reproduce**

1. Apply the 10% coupon. Total shows $54.00.
2. Remove one item.
3. Check the order total.

**Expected result:** Coupon is removed and the total is $30.00.

**Actual result:** The $6.00 discount stays and the total is $24.00.

**Possible root cause (not confirmed by code review):** The stored discount may not be recalculated or revalidated when the cart changes.

## BUG-017: Place Order stays disabled after a declined card

| Field | Value |
|---|---|
| Related test | TC-14 (FIX-02) |
| Severity | High |
| Priority | P1 |
| Status | Open |

**Precondition:** Cart has one item. A declining test card and a valid test card are available.

**Steps to reproduce**

1. Go to payment and enter the declining card.
2. Click Place Order and wait for the decline message.
3. Replace the card with the valid card.
4. Try to click Place Order.

**Expected result:** Button is enabled again and the second payment succeeds.

**Actual result:** Button stays disabled. The page must be reloaded and card details entered again.

**Possible root cause (not confirmed by code review):** The button may only be re-enabled on success, with no reset in the error handler.
