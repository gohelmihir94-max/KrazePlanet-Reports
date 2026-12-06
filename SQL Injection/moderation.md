## Title

Time-Based Blind SQLi - Automattic

## Description

**Affected URL:** https://moderation.pwnedbox.site/

A Time-Based Blind SQL Injection vulnerability was identified in the `acctid` parameter of the comment settings functionality. The application processes user-supplied input without properly validating or safely handling SQL queries. By injecting a time-delay SQL payload, an attacker can influence database query execution and identify the vulnerability through differences in server response times.

## Steps to Reproduce

1. Visit https://moderation.pwnedbox.site/ and log in using the provided lab credentials.
2. Navigate to **Settings → Comment Options**.
3. Modify the comment replacement settings and intercept the resulting GET request using Burp Suite.
4. Identify the `acctid` parameter and send the request to Burp Repeater.
5. Replace the original `acctid` value with the following payload:

   `acctid=419523-sleep(10)`

6. Send the modified request and observe that the server response takes approximately 10 seconds.

## POC (Proof of Concept)

**Lab URL:** https://moderation.pwnedbox.site/

**Affected endpoint:**

`GET https://moderation.pwnedbox.site/index.php?opt=2&acctid=419523-sleep(10)`

**Vulnerable parameter:** `acctid`

**Injected payload:**

`419523-sleep(10)`

**Observed results:**

- Comparison response time: approximately 419 ms.
- Burp Intruder injected response time: approximately 10,285 ms.
- Burp Repeater confirmation: approximately 10,602 ms.
- HTTP response status: 200 OK.

The significant response-time increase after injecting the SQL delay payload demonstrates the time-based behavior.

## Screenshot Evidence

1. Vulnerable Parameter Identification:** Burp Proxy captures the GET request containing the `acctid` parameter while configuring comment replacement settings.
<img width="1919" height="1012" alt="image" src="https://github.com/user-attachments/assets/80100f6f-7f19-4f6b-8125-7ccc310c9df6" />

2. Burp Intruder displays the injected payload and a response time of approximately 10,285 ms.
<img width="1876" height="1011" alt="image" src="https://github.com/user-attachments/assets/824009d8-6747-4d42-84cc-20a70ae4234d" />

3. Burp Repeater confirms the injected request response time of approximately 10,602 ms and displays the HTTP 200 response.
<img width="1919" height="1009" alt="image" src="https://github.com/user-attachments/assets/fed51375-49e6-48a0-9edf-4a6c0f1d6e17" />

## Impact

- It allows attackers to infer information from the database through time-based SQL injection.
- It potentially exposes sensitive database information.
- It may allow unauthorized database operations depending on database privileges and query context.
- It can compromise the confidentiality and integrity of application data.

## Remediation

- Use parameterized queries (prepared statements) instead of dynamically constructed SQL queries.
- Validate the `acctid` parameter and enforce strict integer-only input validation.
- Avoid directly concatenating user-controlled input into SQL statements.
- Apply least-privilege permissions to the database application account.
- Disable detailed database error messages and implement secure error handling.







