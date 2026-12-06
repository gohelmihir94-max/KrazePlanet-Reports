## Title
Time-based Blind SQLi - GSA Bounty

## Description
**Lab URL:** https://collector.pwnedbox.site/
**Affected URL:** https://collector.pwnedbox.site/index.php?url=

A Time-based Blind SQL Injection vulnerability was identified in the CSV to JSON Converter functionality. The application processes user-controlled input without properly handling SQL queries. Conditional SQL payloads containing `SLEEP(10)` caused noticeable response delays, indicating possible SQL injection.

## Steps to Reproduce
1. Open https://collector.pwnedbox.site/ and navigate to the CSV to JSON Converter.
2. Enter `aa` in the CSV Dataset URL field and click **Convert**.
3. Intercept the request using Burp Suite and send it to Intruder.
4. Test the `url` parameter using the payload: `'XOR(select(1)from(select(sleep(10)))a)XOR'Z`
5. Compare response times against a normal request and observe the approximately 10-second delay.

## POC (Proof of Concept)
**Payload:**
```sql
'XOR(select(1)from(select(sleep(10)))a)XOR'Z
```

**Observed Evidence:**
- Normal requests completed without the intentional delay.
- Conditional SQL injection payloads produced approximately 10-second response delays.
- Burp Intruder results demonstrated significant response-time differences.

## Screenshot Evidence
1. **Screenshot 1:** CSV to JSON Converter with the intercepted request in Burp Suite.
<img width="1919" height="1011" alt="image" src="https://github.com/user-attachments/assets/cbbf3dfb-97d7-4355-9697-865bf86b55ba" />

2. **Screenshot 2:** Burp Intruder results showing approximately 10-second response delays.
<img width="1865" height="1035" alt="image" src="https://github.com/user-attachments/assets/d1b08adb-38db-493e-aea1-35bf77e33d3e" />


## Impact
- It allows attackers to perform unauthorized database queries.
- It potentially leads to sensitive database information disclosure.
- It allows attackers to extract database information through time-based inference.

## Remediation
- Filter out SQL injection characters and malicious SQL expressions before processing user input.
- Use parameterized queries and prepared statements instead of dynamically constructed SQL queries.
- Validate and sanitize all user-controlled input on the server side.
- Apply least-privilege permissions to the database account.
