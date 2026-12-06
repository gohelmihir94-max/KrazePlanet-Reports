## Title
Time-based Blind SQLi - IntenseDebate

## Description
**Lab URL:** https://directoryapi.pwnedbox.site/
**Affected URL:** https://directoryapi.pwnedbox.site/index.php?siteId=1001

A Time-based Blind SQL Injection vulnerability was identified in the Comment History functionality. The `siteId` parameter appears vulnerable to SQL injection. Injecting SQL expressions containing `SLEEP(10)` resulted in significant response delays, indicating that the application may execute injected SQL queries.

## Steps to Reproduce
1. Open https://directoryapi.pwnedbox.site/ and navigate to the Comment History page.
2. Intercept the request using Burp Suite. The affected parameter is `siteId`.
3. Send the request to Burp Intruder and configure the `siteId` value as the payload position.
4. Test the parameter using the payload: `10011820and(select(0)from(select(sleep(10)))a)--%20wxyw`
5. Compare the response times with normal requests. Observe the approximately 10-second delay for the injected payload.

## POC (Proof of Concept)
**Affected Parameter:** `siteId`

**Payload:**
```sql
10011820and(select(0)from(select(sleep(10)))a)--%20wxyw
```

**Observed Evidence:**
- Normal requests returned significantly faster responses.
- The injected sleep payload produced an approximately 10-second response delay.
- Burp Intruder recorded a response time of approximately 10,273 milliseconds.

## Screenshot Evidence
1. **Screenshot 1:** Comment History page with the `siteId` parameter captured in Burp Suite.
<img width="1918" height="1022" alt="image" src="https://github.com/user-attachments/assets/f3aace41-416f-49d4-90e5-54c2d641ca02" />

2. **Screenshot 2:** Burp Intruder results showing the injected SQL payload and approximately 10-second response delay.
   <img width="1872" height="1006" alt="image" src="https://github.com/user-attachments/assets/12bcb664-fd5c-4e57-aa80-e8782e14ffc5" />


## Impact
- It allows attackers to execute unauthorized database queries.
- It potentially leads to sensitive database information disclosure.
- It allows attackers to extract database information through time-based inference.

## Remediation
- Use parameterized queries and prepared statements instead of dynamically constructed SQL queries.
- Validate the `siteId` parameter as an integer on the server side.
- Avoid directly concatenating user-controlled input into SQL statements.
- Apply least-privilege permissions to the database account.
