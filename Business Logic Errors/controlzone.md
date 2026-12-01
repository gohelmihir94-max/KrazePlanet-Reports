## Title
Negative Quantity Manipulation Allows Reduction of Checkout Total

## Description
**Affected URL:** https://controlzone.pwnedbox.site/

The application is vulnerable to negative quantity manipulation in its shopping cart functionality. The `/cart/update` endpoint accepts a negative value through the client-controlled `quantity` parameter without proper server-side validation.

By intercepting the cart update request in Burp Suite and changing the quantity to `-2`, the application calculates a negative subtotal of ₹4,298 for the product. This negative amount is deducted from the overall cart total, reducing the checkout amount from ₹6,747 to ₹300.

## Steps to Reproduce
1. Open https://controlzone.pwnedbox.site/ and add products to the cart.
2. Intercept the cart update request using Burp Suite.
3. Change the `quantity` parameter to `-2` and forward the request.
4. Observe the negative product subtotal and reduced cart total.
5. Proceed to checkout and verify the manipulated amount.

## POC (Proof of Concept)
**Lab Address:** https://controlzone.pwnedbox.site/

**HTTP Method:** POST

**Affected Endpoint:** `/cart/update`

**Modified Request Parameter:**
```http
product_id=3&quantity=-2
```

**Observed Result:**
- The application accepted the negative quantity.
- The product quantity was displayed as `-2`.
- The product subtotal became `-₹4,298`.
- The overall cart total decreased from ₹6,747 to ₹300.
- The checkout page displayed the manipulated amount due as ₹300.

**Screenshot Evidence:**
1. Intercepted `/cart/add` request showing the product being added.
<img width="1919" height="975" alt="image" src="https://github.com/user-attachments/assets/d3fc98b7-0633-4445-9eb4-fae72c29467f" />

2. Intercepted `/cart/update` request with `quantity=-2`.
<img width="1919" height="974" alt="image" src="https://github.com/user-attachments/assets/d3b1dcb2-3b9a-406d-bc7b-8329378ebf03" />

3. Shopping cart displaying the negative quantity and subtotal of `-₹4,298`.
<img width="1919" height="981" alt="image" src="https://github.com/user-attachments/assets/6f334202-9958-48b7-9616-722e51f2b60f" />

4. Checkout page showing the reduced amount due of ₹300.
<img width="1919" height="782" alt="image" src="https://github.com/user-attachments/assets/77f70483-bc3f-40f6-99fd-d438c8c6c9cf" />


*Note: The checkout page identifies itself as a simulated payment environment; no real transaction is demonstrated.*

## Impact
An attacker could manipulate cart quantities to reduce the calculated order total.

- Reduce the checkout amount through negative product quantities.
- Manipulate order calculations and payment amounts.
- Potentially obtain products at an incorrectly reduced price if the same validation weakness exists in the actual order-processing workflow.

## Remediation
1. Reject zero and negative quantities through strict server-side validation.
2. Enforce a valid quantity range before updating the shopping cart.
3. Calculate all subtotals and order totals on the server using trusted product prices.
4. Revalidate cart quantities and totals before creating an order or processing payment.
5. Never trust client-controlled values for financial calculations.
