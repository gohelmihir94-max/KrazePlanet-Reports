## Title

Time-Based Blind SQL Injection - DoD IT Personnel Portal

## Description

**Affected URL:** [https://ajax.pwnedbox.site/index.php](https://ajax.pwnedbox.site/index.php)

A time-based blind SQL injection vulnerability was identified in the online application submission functionality of the DoD IT Personnel Portal. The vulnerability exists in the `entryid` parameter, where user-controlled input is processed without adequate SQL injection protection. By injecting SQL expressions containing conditional `SLEEP()` functions, an attacker can cause measurable server-side delays and potentially infer information from the underlying database through response-time analysis.

## Steps to Reproduce

1. Navigate to [https://ajax.pwnedbox.site/](https://ajax.pwnedbox.site/) and open the Apply Online page.
2. Fill in the application form with sample information and submit it.
3. Intercept the POST request to `/index.php` using Burp Suite.
4. Send the request to Burp Suite Intruder and configure the `entryid` parameter as the payload position.
5. Inject a time-based SQL payload and compare the response times against a normal request.

## POC (Proof of Concept)

**Affected Parameter:** `entryid`

**Payload:**

```
1 AND (SELECT(0)FROM(SELECT(SLEEP(10)))a)-- -wxyw
```

**Observed Results:**

- Normal request response time: approximately 619 ms.
- Injected request response time: approximately 10,252 ms.
- HTTP response status: 200 OK.
- Response body: `{"success": false, "error": "Entry not found"}`

The approximately 10-second delay compared with the normal response indicates time-based blind SQL injection behavior.

## Screenshot Evidence

**Screenshot 1 – Intercepted Application Request:** Shows the DoD IT Personnel Portal application form and the intercepted POST request highlighting the `entryid` parameter.
 <img width="1919" height="1028" alt="image" src="https://github.com/user-attachments/assets/4e1dde3e-9431-4e0d-b19c-83e8a9b80ff9" />


**Screenshot 2 – Intruder Results:** Shows the injected SQL payload and the response time increasing to approximately 10,252 ms compared with the normal response of approximately 619 ms.
 <img width="1899" height="997" alt="image" src="https://github.com/user-attachments/assets/b0e3e623-edfa-45e6-9dd8-7ab5508bd305" />


## Impact

- It allows attackers to potentially extract sensitive database information.
- It may expose confidential application and user data.
- It allows unauthorized database operations depending on database privileges.
- It may affect application availability through resource-intensive database queries.

## Remediation

- Use prepared statements and parameterized queries for all database operations.
- Validate and sanitize the `entryid` parameter before processing.
- Avoid dynamically constructing SQL queries using user-controlled input.
- Apply least-privilege permissions to database accounts.
- Implement query timeouts and monitor suspicious database activity.

##
