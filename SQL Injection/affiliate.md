## Title

Time-Based Blind SQL Injection - Referer Header (Lab 107)

## Description

**Affected URL:** https://affiliate.pwnedbox.site/

A Time-Based Blind SQL Injection vulnerability was identified in the `Referer` HTTP header. The application processes user-controlled header values without properly validating or safely handling SQL queries. By injecting a time-delay SQL payload into the Referer header, an attacker can influence database query execution and identify the vulnerability through differences in server response times.

## Steps to Reproduce

1. Visit https://affiliate.pwnedbox.site/ and open **SQL Injection Lab 107 – Referer Header - Blind Time-based SQLi**.
2. Intercept the GET request to `https://affiliate.pwnedbox.site/` using Burp Suite.
3. Identify the `Referer` header in the intercepted request.
4. Send the request to Burp Intruder or Repeater and modify the Referer header using the following payload:

   `https://pwnedbox.site/'XOR(select(0)from(select(sleep(10)))a)XOR'Z`

5. Send the request and observe the approximately 10-second response delay.

## POC (Proof of Concept)

**Lab URL:** https://affiliate.pwnedbox.site/

**HTTP Method:** GET

**Vulnerable input:** `Referer` HTTP header

**Injected payload:**

`'XOR(select(0)from(select(sleep(10)))a)XOR'Z`

**Observed results:**

- Normal response time: approximately 617 ms.
- Intruder response time: approximately 10,272 ms.
- Repeater response time: approximately 10,274 ms.
- HTTP response status: 200 OK.

The significant response-time difference confirms time-based SQL injection behavior through the Referer header.

## Screenshot Evidence

1. **Screenshot 1 – Vulnerable Header Identification:** Burp Proxy captures the GET request and identifies the `Referer` header as the injection point.
   <img width="1918" height="1017" alt="image" src="https://github.com/user-attachments/assets/61a26636-b105-4a69-a0e3-84d7412b98fc" />

2. **Screenshot 2 – Intruder SQL Injection Confirmation:** Burp Intruder demonstrates the injected SQL payload and records response times of approximately 10,272–10,259 ms.
   <img width="1873" height="1009" alt="image" src="https://github.com/user-attachments/assets/9ec289a3-b592-4840-916c-687dc6375393" />


3. **Screenshot 3 – Repeater SQL Injection Confirmation:** Burp Repeater confirms the injected payload in the Referer header, with a response time of approximately 10,274 ms and HTTP 200 OK.
   <img width="1917" height="959" alt="image" src="https://github.com/user-attachments/assets/91feb870-c66b-48e5-8d7c-122f9804f010" />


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
