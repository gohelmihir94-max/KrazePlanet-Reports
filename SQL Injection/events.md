## Title
Time-based Blind SQLi - Rocket.Chat

## Description
**Affected URL:** https://events.pwnedbox.site/index.php?addstats

A Time-based Blind SQL Injection vulnerability was identified in the `new` parameter of the event statistics endpoint. The application appears to process user-controlled input without properly sanitizing SQL queries. Injecting a SQL payload containing `SLEEP(10)` caused an approximately 10-second response delay, indicating potential SQL injection.

## Steps to Reproduce
1. Open https://events.pwnedbox.site/ and navigate to the Rocket.Chat page.
2. Intercept the request using Burp Suite when the page loads.
3. Send the GET request to Burp Suite Repeater.
4. Modify the `new` parameter with the following payload: `01%20and%20(select(0)from(select(sleep(10)))a)--%20wxyw`
5. Send the request and observe the response time in Burp Suite.

## POC (Proof of Concept)

**Affected Parameter:** `new`

**Payload:**
```sql
01 and (select(0)from(select(sleep(10)))a)-- wxyw
```

**Observed Evidence:**
- The original request was intercepted during page loading.
- The modified request returned HTTP 200 OK.
- Burp Suite Repeater recorded an execution time of approximately 10,633 milliseconds.

## Screenshot Evidence

1. **Screenshot 1:** Intercepted request showing the `new` parameter in the event statistics endpoint.
<img width="1919" height="1019" alt="image" src="https://github.com/user-attachments/assets/3e5af069-d73d-4321-bed7-81ba61b0d011" />

2. **Screenshot 2:** Modified SQL injection payload and approximately 10.6-second response time in Burp Suite Repeater.
<img width="1913" height="1014" alt="image" src="https://github.com/user-attachments/assets/bb21e219-e1d8-457b-82ef-b762c6993727" />


## Impact
- It allows attackers to perform unauthorized database queries.
- It potentially leads to sensitive database information disclosure.
- It allows attackers to extract database information through time-based inference.

## Remediation
- Use parameterized queries and prepared statements instead of dynamically constructed SQL queries.
- Validate and sanitize all user-controlled input on the server side.
- Avoid directly concatenating user input into SQL statements.
- Apply least-privilege permissions to the database account.
