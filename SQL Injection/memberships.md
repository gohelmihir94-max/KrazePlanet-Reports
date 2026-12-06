## Title

Time-Based Blind SQL Injection - Acronis Czech Republic

## Description

**Affected URL:** [https://memberships.pwnedbox.site/](https://memberships.pwnedbox.site/)

A time-based blind SQL injection vulnerability was identified in the login functionality of the Acronis Czech Republic portal. The vulnerability exists in the `log` parameter, where user-controlled input is processed without adequate SQL injection protection. By injecting conditional SQL expressions containing `SLEEP()`, an attacker can cause measurable server-side delays and potentially retrieve information from the underlying database through response-time analysis.

## Steps to Reproduce

1. Navigate to [https://memberships.pwnedbox.site/](https://memberships.pwnedbox.site/) and access the login page.
2. Enter sample credentials in the username and password fields.
3. Intercept the login POST request using Burp Suite.
4. Send the request to Burp Suite Intruder and configure the `log` parameter as the payload position.
5. Inject the time-based SQL payload and compare the response times with a normal request.

## POC (Proof of Concept)

**Affected Parameter:** `log`

**Payload:**

```sql
1' XOR(94102*if(now()=sysdate(),sleep(10),0))XOR'Z
```

**Observed Results:**

- Normal request response time: approximately 278–279 ms.
- Injected request response time: approximately 10,265 ms.
- HTTP response status: 200 OK.

The approximately 10-second response delay indicates time-based blind SQL injection behavior.

## Screenshot Evidence

**Screenshot 1 – Intercepted Login Request:** Shows the Acronis Czech Republic login page and the intercepted POST request highlighting the `log` parameter.
<img width="1912" height="1023" alt="image" src="https://github.com/user-attachments/assets/52be9e6f-30ee-47f5-a45d-c61da80506d9" />


**Screenshot 2 – Intruder Results:** Shows the injected SQL payload and the response time increasing to approximately 10,265 ms compared with the normal response of approximately 278 ms.
<img width="1916" height="1013" alt="image" src="https://github.com/user-attachments/assets/f396ffa7-5c67-47d0-96fd-84252031cd9e" />


## Impact

- It allows attackers to potentially extract sensitive database information.
- It may expose confidential application and user data.
- It allows unauthorized database operations depending on database privileges.
- It may affect application availability through resource-intensive database queries.

## Remediation

- Use prepared statements and parameterized queries for all database operations.
- Validate and sanitize the `log` parameter before processing.
- Avoid dynamically constructing SQL queries using user-controlled input.
- Apply least-privilege permissions to database accounts.
- Implement query timeouts and monitor suspicious database activity.


