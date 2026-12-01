## Title
Coupon Stacking via Request Replay Allows Applying the Same Discount Multiple Times

## Description
**Affected URL:** https://controllers.pwnedbox.site/

The coupon application functionality is vulnerable to request replay. The `/subdomains/controllers/cart/apply-coupon` endpoint accepts repeated requests containing the same coupon code, `WELCOME20`.

By replaying the coupon application request multiple times using Burp Suite Repeater, the application displays multiple success messages stating that the coupon was applied successfully. The cart subsequently displays a discount of ₹9,884 and a reduced order total, despite the interface stating that only one coupon can be used per order.

## Steps to Reproduce
1. Log in to https://controllers.pwnedbox.site/ and add a product to the cart.
2. Apply the `WELCOME20` coupon while intercepting the request in Burp Suite.
3. Send the same `/subdomains/controllers/cart/apply-coupon` request multiple times using Repeater.
4. Return to the cart and observe the repeated success messages and updated discount.

## POC (Proof of Concept)
**Lab Address:** https://controllers.pwnedbox.site/

**HTTP Method:** POST

**Affected Endpoint:** `/subdomains/controllers/cart/apply-coupon`

**Request Parameter:**
```http
coupon_code=WELCOME20
```

**Request Replay:** The same coupon application request was replayed multiple times using Burp Suite Repeater.

**Observed Result:**
- Burp Repeater returned `302 Found` and redirected to the cart.
- The cart displayed three success messages: `Coupon WELCOME20 applied successfully.`
- The displayed coupon discount was ₹9,884.
- The final cart total was reduced from ₹19,899 to ₹10,015.
- The interface still stated that only one coupon can be used per order.

**Screenshot Evidence:**
1. Original cart and intercepted coupon application request.
<img width="1918" height="1027" alt="image" src="https://github.com/user-attachments/assets/2e5db836-2112-44dc-bdd5-98345ad8024f" />

2. Replayed coupon request in Burp Suite Repeater.
<img width="1919" height="955" alt="image" src="https://github.com/user-attachments/assets/a7ce81b4-9722-4cbd-840f-194672296be9" />

3. Cart displaying repeated success messages and the updated discount and total.
<img width="1919" height="972" alt="image" src="https://github.com/user-attachments/assets/95014c1b-81ae-4341-8efd-2e69aee3107e" />


## Impact
An attacker may be able to abuse coupon request replay to obtain discounts beyond the intended coupon policy.

- Repeatedly submit the same coupon application request.
- Potentially receive unauthorized additional discounts.
- Cause incorrect order totals and financial losses if the same behavior affects actual order processing.

## Remediation
1. Enforce coupon usage limits on the server.
2. Ensure a coupon can only be applied once per order.
3. Make coupon application operations idempotent.
4. Recalculate discounts and order totals on the server using trusted values.
5. Validate coupon eligibility and existing coupon usage before processing every request.
