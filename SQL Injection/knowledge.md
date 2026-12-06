## Title

Time-Based Blind SQL Injection - DoD Research Publications

## Description

**Affected URL:** https://knowledge.pwnedbox.site/index.php

A Time-Based Blind SQL Injection vulnerability was identified in the `authors` parameter of the Publications Search functionality. The application processes user-supplied input without properly validating or safely handling SQL queries. By injecting a time-delay SQL payload into the parameter, an attacker can influence database query execution and identify the vulnerability through differences in server response times.

## Steps to Reproduce

1. Visit https://knowledge.pwnedbox.site/ and navigate to **Publications → Search Publications**.
2. Enter `2017` in the Year field and `a` in the Author(s) field.
3. Submit the search form and intercept the POST request to `/index.php` using Burp Suite.
4. Send the intercepted request to Burp Intruder and configure the `authors` parameter as the payload position.
5. Inject the following SQL payload into the `authors` parameter:

   `1'XOR(select(1)from(select(sleep(10)))a)XOR'Z`

6. Start the Intruder attack and observe the significant increase in the response time for the injected payload.

## POC (Proof of Concept)

**Lab URL:** https://knowledge.pwnedbox.site/index.php

**HTTP Method:** POST

**Vulnerable parameter:** `authors`

**Additional parameter:** `years=2017`

**Injected payload:**

`1'XOR(select(1)from(select(sleep(10)))a)XOR'Z`

**Observed results:**

- Normal response time: approximately 246–268 ms.
- Injected response time: approximately 10,247 ms.
- HTTP response status: 200 OK.
- Response content: JSON containing publication search results.

The approximately 10-second response delay demonstrates the time-based SQL injection behavior.

## Screenshot Evidence

1. **Screenshot 1 – Vulnerable Parameter Identification:** Burp Proxy captures the multipart/form-data POST request containing the `years` and `authors` parameters. The search functionality displays a JSON parsing error.
<img width="1919" height="977" alt="image" src="https://github.com/user-attachments/assets/139e9937-8fb6-41f8-8fb2-0dcf93ede393" />

2. **Screenshot 2 – Intruder SQL Injection Confirmation:** Burp Intruder demonstrates the injected SQL payload in the `authors` parameter and records a response time of approximately 10,247 ms, compared with normal responses of approximately 246–268 ms.
<img width="1869" height="1017" alt="image" src="https://github.com/user-attachments/assets/444dc8a8-b03b-4e83-bd68-fb8741a4f7dd" />

<img width="1919" height="1016" alt="image" src="https://github.com/user-attachments/assets/752fa568-e5f6-4ef7-80e6-ecbc15b63eed" />

## Impact

- It allows attackers to infer information from the database through time-based SQL injection.
- It potentially exposes sensitive database information.
- It may allow unauthorized database operations depending on database privileges and query context.
- It can compromise the confidentiality and integrity of application data.

## Remediation

- Use parameterized queries (prepared statements) instead of dynamically constructed SQL queries.
- Validate the `authors` parameter and apply appropriate input validation.
- Avoid directly concatenating user-controlled input into SQL statements.
- Apply least-privilege permissions to the database application account.
- Disable detailed database error messages and implement secure error handling.
