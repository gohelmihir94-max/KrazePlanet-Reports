## Title
Client-Side Price Manipulation Allows Purchasing Any Product for $1

## Description
**Affected URL:** https://stitchly.pwnedbox.site/

The application is vulnerable to client-side price manipulation in its add-to-cart functionality. The product page displays the original price of $64.00, but the application accepts the product price through the client-controlled `unit_price_cents` parameter.

By intercepting the add-to-cart request using Burp Suite and changing this parameter to `1`, the application accepts the modified price. The cart displays the product price as $0.01, and the manipulated price is also retained during checkout.

## Steps to Reproduce
1. Open https://stitchly.pwnedbox.site/ and select a product.
2. Intercept the add-to-cart request using Burp Suite.
3. Change `unit_price_cents` to `1` and forward the request.
4. Open the cart and verify that the product price is $0.01.
5. Proceed to checkout and complete the order.
6. Observe the order confirmation showing the manipulated price.

## POC (Proof of Concept)
**Lab Address:** https://stitchly.pwnedbox.site/

**HTTP Method:** POST

**Endpoint:** `/index.php?action=add-to-cart`

**Modified Request Parameter:**
```http
product_id=2&unit_price_cents=1&size=S&qty=1
```

**Original Product Price:** $64.00

**Modified Parameter:**
```text
unit_price_cents=1
```

**Observed Result:**
- The application accepted the modified add-to-cart request.
- The cart displayed the product price as $0.01.
- Checkout completed successfully.
- The application generated Order #3 and recorded the product price as $0.01.
- The order confirmation displayed a total charged of $8.01, including $8.00 shipping.

**Screenshot Evidence:**
1. Product page showing the original $64.00 price and the intercepted request containing `unit_price_cents=1`.
<img width="1919" height="995" alt="image" src="https://github.com/user-attachments/assets/a406ddfb-883d-487c-899a-acd9ff1bdb59" />

2. Shopping cart showing the manipulated product price of $0.01.
<img width="1919" height="966" alt="image" src="https://github.com/user-attachments/assets/193d66e2-ccd5-4741-ad69-73de717ce8e1" />

3. Order confirmation showing successful order placement and the product price of $0.01.
<img width="1919" height="964" alt="image" src="https://github.com/user-attachments/assets/b2771f6a-df31-4139-821d-3f0391947071" />


## Impact
An attacker can manipulate product prices by modifying client-controlled request parameters.

- Purchase products at prices significantly below their intended value.
- Cause direct financial losses to the business.
- Manipulate order totals and product pricing during checkout.
- Exploit the weakness repeatedly to place unauthorized low-value orders.

## Remediation
1. Never trust product prices submitted by the client.
2. Retrieve the actual product price from the server-side database using the product ID.
3. Calculate cart subtotals, discounts, shipping, and order totals exclusively on the server.
4. Revalidate product prices during checkout and before payment processing.
5. Reject or ignore client-submitted price values.
