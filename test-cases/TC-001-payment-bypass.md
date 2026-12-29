# TC-001: Plan must not upgrade without a completed Stripe payment

**Module:** Billing / Stripe Checkout
**Type:** Security, negative test
**Priority:** High
**Severity if it fails:** Critical

## Objective
Verify that opening the success URL with the session ID of an unpaid
Checkout session does not upgrade the user's plan.

## Preconditions
- Stripe is in test mode
- The user has a registered account on the Free plan

## Steps
1. Log in to the application.
2. Click **Profile**, then **Billing**.
3. Open the browser's DevTools and go to the **Network** tab.
4. Choose a paid plan and click **Buy Now**.
5. Find the checkout request and copy the `cs_test_...` value of the `success_token` parameter in the body.
6. Without completing the payment, open this URL with that session ID:
   `https://example.com/order/success?session_id=cs_test_a1b2c3d4e5f6g7h8i9j0`
7. Go back to **Billing**, refresh and check the current plan.

## Expected result
- The plan does not upgrade, even if the success popup appears.
- No paid features, invoice or payment record are created.

## Actual result


## Impact
If this test fails, a user could get a paid plan without paying,
causing direct revenue loss.

## Recommended safeguards
- Never treat a visit to the success URL as proof of payment.
- Verify the session with Stripe on the server, including its
  `payment_status`.
- Check that the session belongs to the logged-in user and matches
  the selected plan.
- Grant access through signature-verified webhooks, and process each
  session only once.

## Regression check
- A completed payment upgrades the correct plan exactly once.
- An unpaid, expired or another user's session ID upgrades nothing.
