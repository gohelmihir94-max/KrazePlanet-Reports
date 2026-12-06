## Title

Time-Based Blind SQL Injection - Industrial

## Description

**Affected URL:** https://industrial.pwnedbox.site/

A Time-Based Blind SQL Injection vulnerability was identified in the `offset` parameter of the Industrial website. The application appears to process user-supplied input without properly validating or safely handling SQL queries. By injecting a conditional SQL payload containing the `SLEEP()` function, an attacker can influence database query execution and identify the vulnerability through increased server response times.

## Steps to Reproduce

1. Visit https://industrial.pwnedbox.site/ and capture the GET request using Burp Suite.
2. Send the captured request to Burp Suite Repeater.
3. Identify the `offset` parameter in the request.
4. Inject the following SQL payload into the `offset` parameter:

   `1;SELECT IF((8303>8302),SLEEP(10),2356)#`

5. Send the modified request and observe the server response.
6. Observe the significant increase in response time, approximately 10 seconds, confirming time-based SQL injection behavior.

## POC (Proof of Concept)

**Lab URL:** https://industrial.pwnedbox.site/

**HTTP Method:** GET

**Vulnerable parameter:** `offset`

**Injected payload:**

`1;SELECT IF((8303>8302),SLEEP(10),2356)#`

**Observed results:**

- HTTP response status: 200 OK.
- Response time: approximately 10,572 ms.
- Response length: 9,451 bytes.
- Response content: XML sitemap index.
- The injected conditional SQL statement evaluates to TRUE and triggers the `SLEEP(10)` function.

The approximately 10-second response delay provides evidence of time-based SQL injection in the `offset` parameter.

## Screenshot Evidence

1. **Screenshot 1 – Parameter Discovery:** X8 identifies the `offset` parameter as reflected during parameter discovery on the Industrial website.
<img width="1074" height="228" alt="image" src="https://github.com/user-attachments/assets/d6f871d7-dd51-47e9-a1ae-a83095fabbfc" />


2. **Screenshot 2 – SQL Injection Confirmation:** Burp Suite Repeater demonstrates the injected conditional SQL payload in the `offset` parameter and records a response time of approximately 10,572 ms.
<img width="1919" height="1034" alt="image" src="https://github.com/user-attachments/assets/7070780a-2ab1-4003-ab77-5323b5006784" />


## Impact

- It allows attackers to infer information from the database through time-based SQL injection.
- It potentially exposes sensitive database information.
- It may allow unauthorized database operations depending on database privileges and query context.
- It can compromise the confidentiality and integrity of application data.

## Remediation

- Use parameterized queries (prepared statements) instead of dynamically constructed SQL queries.
- Validate the `offset` parameter and apply appropriate input validation.
- Avoid directly concatenating user-controlled input into SQL statements.
- Apply least-privilege permissions to the database application account.
- Disable detailed database error messages and implement secure error handling.
