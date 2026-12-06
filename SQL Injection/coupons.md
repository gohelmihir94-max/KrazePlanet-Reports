## Title

Time-Based Blind SQLi - Automattic (WooCommerce)

## Description

**Affected URL:** [https://coupons.pwnedbox.site/](https://coupons.pwnedbox.site/)

A time-based blind SQL injection vulnerability was identified in the WooCommerce Coupons by Date report. The vulnerability exists in the `coupon_codes` parameter, where user-controlled input is processed without adequate SQL injection protection. By injecting SQL expressions containing conditional SLEEP() functions, an attacker can cause measurable server response delays and potentially infer information from the underlying database.

## Steps to Reproduce

1. Log in to the WordPress admin panel at [https://coupons.pwnedbox.site/](https://coupons.pwnedbox.site/).
2. Navigate to WooCommerce → Reports → Coupons by Date.
3. Enter a coupon code and intercept the GET request using Burp Suite.
4. Send the request to Burp Suite Intruder and configure the coupon_codes parameter as the payload position.
5. Inject the time-based SQL payload and compare the response times against a normal request.

## POC (Proof of Concept)

**Affected Parameter:** coupon_codes

**Payload:**
1'XOR(94102\*if(now()=sysdate(),sleep(10),0))XOR'Z

**Observed Results:**

- Normal request response time: approximately 644 ms.
- Injected request response time: approximately 10,283 ms.
- HTTP response status: 200 OK.

The approximately 10-second response delay indicates time-based blind SQL injection behavior.

## Screenshot Evidence

**Screenshot 1 – Intercepted Request:** Shows the WooCommerce Coupons by Date interface and the intercepted GET request highlighting the vulnerable coupon_codes parameter.
<img width="1919" height="1022" alt="image" src="https://github.com/user-attachments/assets/363e19f1-4de3-4c8a-9bc3-0dd0eea68185" />


**Screenshot 2 – Intruder Results:** Shows the injected SQL payload and the response time increasing to approximately 10,283 ms compared with the normal response of 644 ms.
<img width="1916" height="1009" alt="image" src="https://github.com/user-attachments/assets/c1d07a7c-9372-4a9a-b603-2537190fee75" />


## Impact

- It allows attackers to potentially extract sensitive database information.
- It may expose confidential application and customer data.
- It allows unauthorized database operations depending on database privileges.
- It may affect application availability through resource-intensive queries.

## Remediation

- Use prepared statements and parameterized queries for database operations.
- Validate and sanitize the coupon_codes parameter before database processing.
- Avoid dynamically constructing SQL queries using user-controlled input.
- Apply least-privilege permissions to database accounts.
- Implement query timeouts and monitor suspicious database activity.

##
