\## Title

Time-Based Blind SQLi - Automattic

## Description

**Affected URL:** https://moderation.pwnedbox.site/

A Time-Based Blind SQL Injection vulnerability was identified in the `acctid` parameter of the comment settings functionality. The application processes user-supplied input without properly validating or safely handling SQL queries. By injecting a time-delay SQL payload, an attacker can influence database query execution and observe differences in server response times.

## Steps to Reproduce

1. Log in to the application and navigate to **Settings → Comment Options**.
2. Configure the comment replacement settings and intercept the request using Burp Suite.
3. Identify the `acctid` parameter in the GET request.
4. Send the request to Burp Repeater and modify the parameter using the following payload:

   `acctid=419523-sleep(10)`

5. Send the request and observe that the server response takes approximately 10 seconds compared with the normal response time.

## POC (Proof of Concept)

**Injected parameter:**

`acctid=419523-sleep(10)`

**Observed results:**

- Normal response time: approximately 419 ms.
- Injected response time: approximately 10,285 ms (Intruder).
- Repeater confirmation: approximately 10,602 ms.
- HTTP response status: 200 OK.

The significant response-time difference demonstrates that the injected SQL payload affects database query execution.

## Screenshot Evidence

1. **Screenshot 1 – Vulnerable Parameter Identification:** Burp Proxy captures the GET request containing the `acctid` parameter in the comment settings functionality.
<img width="1919" height="1012" alt="image" src="https://github.com/user-attachments/assets/80100f6f-7f19-4f6b-8125-7ccc310c9df6" />


2. **Screenshot 2 – Time-Based SQL Injection Testing:** Burp Intruder demonstrates a significant response-time increase of approximately 10,285 ms using the injected SQL payload.
<img width="1876" height="1011" alt="image" src="https://github.com/user-attachments/assets/824009d8-6747-4d42-84cc-20a70ae4234d" />


3. **Screenshot 3 – Repeater Confirmation:** Burp Repeater confirms the time delay, recording approximately 10,602 ms for the injected request.
<img width="1919" height="1009" alt="image" src="https://github.com/user-attachments/assets/fed51375-49e6-48a0-9edf-4a6c0f1d6e17" />




## Impact

- It allows attackers to infer information from the database through time-based SQL injection.
- It potentially exposes sensitive database information.
- It may allow unauthorized database operations depending on the database privileges and query context.
- It can compromise the confidentiality and integrity of application data.

## Remediation

- Use parameterized queries (prepared statements) instead of dynamically constructed SQL queries.
- Validate the `acctid` parameter and enforce strict integer-only input validation.
- Avoid directly concatenating user-controlled input into SQL statements.
- Apply least-privilege permissions to the database application account.
- Disable detailed database error messages and implement secure error handling.
