## Title
Client-Side Price Tampering in Add-to-Cart Lets You Buy Items at Any Price

## Description
**Affected URL:** https://retailzone.pwnedbox.site/subdomains/retailzone/

The Add-to-Cart functionality is vulnerable to price parameter tampering. The application accepts the product price directly from the client-side request without properly validating it against the actual product price stored on the server.

By intercepting the `POST /subdomains/retailzone/cart/add` request and changing the `price` parameter from the original ₹699 to ₹6, the application adds the product to the cart at the modified price. The manipulated price is also reflected in the subsequent order.

## Steps to Reproduce
1. Log in to https://retailzone.pwnedbox.site/subdomains/retailzone/.
2. Select the Sunscreen SPF 50+ PA++++ product, originally priced at ₹699.
3. Click **Add to Bag** and intercept the request using Burp Suite.
4. Change the `price` parameter from `699` to `6` and forward the request.
5. Verify that the cart displays the product at ₹6.
6. Proceed with checkout and verify the price in the resulting order.

## POC (Proof of Concept)
**Lab Address:** https://retailzone.pwnedbox.site/subdomains/retailzone/

**HTTP Method:** POST

**Affected Endpoint:** `/subdomains/retailzone/cart/add`

**Modified Request Parameters:**
```http
_csrf=<valid_csrf_token>
&product_id=19
&price=6
&size=One+Size
```

**Observed Result:**
- Original product price: ₹699.
- Modified request price: ₹6.
- The cart accepted the modified price and displayed the product for ₹6.
- Checkout proceeded with the manipulated product price.
- The resulting order showed the product price as ₹6, delivery charge as ₹99, and total paid as ₹105.
- The order page displayed the order as placed and delivered.

**Screenshot Evidence:**
1. Burp Suite showing the intercepted Add-to-Cart request with `price=6`.
<img width="1919" height="970" alt="image" src="https://github.com/user-attachments/assets/f8df32f4-af33-4c47-b7d7-b7b0fceba98e" />

2. Shopping bag displaying the product at ₹6 instead of ₹699.
<img width="1919" height="964" alt="image" src="https://github.com/user-attachments/assets/de55d1e0-4553-49bf-8e05-0ceaf47a5ab0" />

3. Order confirmation showing the manipulated product price of ₹6 and total paid of ₹105.
<img width="1919" height="969" alt="image" src="https://github.com/user-attachments/assets/ce26b62c-892c-45df-af0b-4437461465bb" />


## Impact
An attacker can manipulate product prices by modifying client-side request parameters, potentially purchasing products for significantly less than their actual listed prices.

- Financial losses due to unauthorized price reductions.
- Circumvention of intended product pricing.
- Abuse of the shopping and checkout functionality.
- Potential revenue loss if exploited across multiple products or orders.

## Remediation
1. Never trust product prices supplied by the client.
2. Retrieve the actual product price from the server-side database using the product ID.
3. Calculate cart subtotals and order totals exclusively on the server.
4. Validate product prices again during checkout.
5. Reject or ignore client-supplied price modifications.
