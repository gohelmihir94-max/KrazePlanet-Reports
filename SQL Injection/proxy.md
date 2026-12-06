## Title

Time-Based Blind SQL Injection - X-Forwarded-For Header (Lab 108)

## Description

**Affected URL:** https://proxy.pwnedbox.site/

A Time-Based Blind SQL Injection vulnerability was identified in the `X-Forwarded-For` HTTP header. The application processes user-controlled header values without properly validating or safely handling SQL queries. By injecting a time-delay SQL payload into the header, an attacker can influence database query execution and identify the vulnerability through differences in server response times.

## Steps to Reproduce

1. Visit https://proxy.pwnedbox.site/ and open **SQL Injection Lab 108 – X-Forwarded-For Header - Blind Time-based SQLi**.
2. Intercept the GET request using Burp Suite.
3. Identify the `X-Forwarded-For` header in the intercepted request.
4. Send the request to Burp Intruder and configure the header value as the payload position.
5. Inject the following SQL payload:

   `1'XOR(select(1)from(select(sleep(10)))a)XOR'Z`

6. Start the Intruder attack and observe the significant increase in response time for the injected payload.

## POC (Proof of Concept)

**Lab URL:** https://proxy.pwnedbox.site/

**HTTP Method:** GET

**Vulnerable input:** `X-Forwarded-For` HTTP header

**Original header value:** `103.249.234.7`

**Injected payload:**

`1'XOR(select(1)from(select(sleep(10)))a)XOR'Z`

**Observed results:**

- Normal response time: approximately 495–603 ms.
- First injected response time: approximately 10,349 ms.
- Second injected response time: approximately 10,288 ms.
- HTTP response status: 200 OK.

The approximately 10-second response delay confirms time-based SQL injection behavior through the `X-Forwarded-For` header.

## Screenshot Evidence

1. **Screenshot 1 – Vulnerable Header Identification:** Burp Proxy captures the GET request and identifies the `X-Forwarded-For` header containing the original IP address. The lab interface confirms the X-Forwarded-For Header testing functionality.
   <img width="1918" height="1015" alt="image" src="https://github.com/user-attachments/assets/562b3d13-f145-4e5c-bbd2-57aed2e78ff4" />

2. **Screenshot 2 – Intruder SQL Injection Confirmation:** Burp Intruder demonstrates the injected SQL payload in the `X-Forwarded-For` header and records response times of approximately 10,349 ms and 10,288 ms, compared with normal responses of approximately 495–603 ms.
   <img width="1870" height="1014" alt="image" src="https://github.com/user-attachments/assets/a895298c-3dcf-42da-b352-242007069625" />

## Impact

- It allows attackers to infer information from the database through time-based SQL injection.
- It potentially exposes sensitive database information.
- It may allow unauthorized database operations depending on database privileges and query context.
- It can compromise the confidentiality and integrity of application data.

## Remediation

- Use parameterized queries (prepared statements) instead of dynamically constructed SQL queries.
- Validate and sanitize user-controlled HTTP header values before processing.
- Avoid directly concatenating user-controlled input into SQL statements.
- Apply least-privilege permissions to the database application account.
- Disable detailed database error messages and implement secure error handling.
