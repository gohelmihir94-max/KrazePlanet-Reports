## Title

Time-Based Blind SQL Injection - crAPI Coupon API

## Description

**Affected URL:** [https://crapi-coupon-sqli.pwnedbox.site/workshop/api/shop/apply_coupon](https://crapi-coupon-sqli.pwnedbox.site/workshop/api/shop/apply_coupon)

A Time-Based Blind SQL Injection vulnerability was identified in the coupon application functionality. The vulnerability exists in the `coupon_code` parameter, where user-controlled input appears to be processed without proper SQL query parameterization. By injecting SQL expressions containing the `SLEEP()` function, an attacker can introduce measurable server-side delays and potentially infer information from the underlying database through response-time analysis.

## Steps to Reproduce

1. Navigate to [https://crapi-coupon-sqli.pwnedbox.site/](https://crapi-coupon-sqli.pwnedbox.site/) and open the **Apply Coupon** functionality.
2. Enter a coupon code and submit the request.
3. Intercept the POST request to `/workshop/api/shop/apply_coupon` using Burp Suite.
4. Send the request to Burp Suite Intruder and configure the `coupon_code` value as the payload position.
5. Inject a time-based SQL payload and observe the response time.

## POC (Proof of Concept)

**Affected Endpoint:** `POST /workshop/api/shop/apply_coupon`

**Affected Parameter:** `coupon_code`

**Original Value:** `TRAC075`

**Injected Payload:**

```sql
TRAC075'XOR(select(0)from(select(sleep(10)))a)XOR'Z
```

**Observed Results:**

- HTTP response status: 400 Bad Request.
- Response time: approximately 10,244 ms.
- The response returned: `TRAC075 coupon already applied`.
- The injected `SLEEP(10)` expression resulted in an approximately 10-second response delay.

The observed delay is consistent with time-based SQL injection behavior.

## Screenshot Evidence

**Screenshot 1 – Intercepted Coupon Request:** Shows the crAPI coupon application interface and the intercepted POST request highlighting the original `coupon_code` parameter.

<img width="1919" height="989" alt="image" src="https://github.com/user-attachments/assets/2b9e6044-55e8-452a-94c8-dc76c0ddd4bb" />


**Screenshot 2 – Intruder Results:** Shows the injected SQL payload, approximately 10,244 ms response time, HTTP 400 status, and the server response.

<img width="1901" height="1018" alt="image" src="https://github.com/user-attachments/assets/df086740-ec60-45ba-bd5e-c085a98441ac" />


## Impact

- It allows attackers to potentially extract sensitive database information through time-based inference.
- It may expose confidential application and user data.
- It potentially allows unauthorized database operations depending on database privileges.
- It may affect application availability through resource-intensive database queries.

## Remediation

- Use prepared statements and parameterized queries for all database operations.
- Validate the `coupon_code` parameter before processing.
- Avoid dynamically constructing SQL queries using user-controlled input.
- Apply least-privilege permissions to database accounts.
- Implement query timeouts and monitor suspicious database activity.

