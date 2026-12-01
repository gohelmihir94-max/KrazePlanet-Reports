## Title
OLO Total price manipulation using negative quantities

## Description
**Affected URL:** https://upserve.pwnedbox.site/

The checkout process does not properly validate item quantities submitted in the order request. By modifying the `quantity` field to a negative value in the `POST /index.php?action=place-order` request, an attacker can manipulate the order calculation.

The application accepted a negative quantity of `-1` for Chocolate Brownie and successfully placed the order, reducing the displayed payment from $19.72 to $5.72.

## Steps to Reproduce
1. Log in to https://upserve.pwnedbox.site/ and add products to the cart.
2. Proceed to checkout and intercept the `POST /index.php?action=place-order` request using Burp Suite.
3. Locate the Chocolate Brownie item in the `charges.items` array.
4. Change its `quantity` value from `1` to `-1`.
5. Forward the request and observe the order confirmation and reduced charge.

## POC (Proof of Concept)
**Lab Address:** https://upserve.pwnedbox.site/

**HTTP Method:** POST

**Affected Endpoint:** `/index.php?action=place-order`

**Vulnerable Parameter:** `charges.items[].quantity`

**Modified Request (relevant JSON excerpt):**
```json
{
  "item_id": "38df8a16-8b09-4aac-8580-944d115618c8",
  "name": "Chocolate Brownie",
  "price": 700,
  "quantity": -1,
  "instructions": "",
  "total": 700
}
```

**Observed Result:**
- Original checkout total: $19.72
- Modified Chocolate Brownie quantity: `-1`
- Order successfully placed.
- Final amount charged: $5.72.
- Order confirmation displayed the negative quantity.

**Screenshot Evidence:**
1. Original checkout page showing the $19.72 total.
<img width="1919" height="986" alt="image" src="https://github.com/user-attachments/assets/cf13c99b-358b-471f-b65c-5d10dc829b51" />

2. Burp Suite request showing the modified quantity of `-1`.
<img width="1919" height="1012" alt="image" src="https://github.com/user-attachments/assets/454fe56f-e362-457f-9b69-88991f62895d" />

3. Order confirmation showing the successful order and $5.72 charge.
<img width="1919" height="963" alt="image" src="https://github.com/user-attachments/assets/2e6eaf07-3233-49ac-a810-b47bed7d3020" />


## Impact
An attacker can manipulate order quantities to reduce the amount charged during checkout.

- Unauthorized manipulation of order totals.
- Financial loss to the business.
- Incorrect order records and inventory calculations.
- Potential abuse of the payment and order-processing workflow.

## Remediation
1. Reject zero and negative quantities through strict server-side validation.
2. Retrieve product prices from the database instead of trusting client-submitted values.
3. Recalculate item subtotals, taxes, tips, and final totals on the server.
4. Validate that every order quantity is a positive integer within permitted limits.
5. Reject inconsistent or tampered order data before processing payment.
