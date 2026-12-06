## Title
Time-Based Blind SQL Injection - Find Place With Name

## Description
**Affected URL:** https://orders.pwnedbox.site/

The Find Place With Name functionality is vulnerable to SQL injection through the `name_to_find` parameter. Submitting a single quote (`'`) triggers a MariaDB syntax error, exposing the backend file and line (`index.php:121`). Further Burp Suite Intruder testing with a conditional `SLEEP(10)` payload produced an approximately 10.4-second response delay, indicating time-based SQL injection.

## Steps to Reproduce
1. Open the lab and access Find Place With Name.
2. Enter a single quote (`'`) in the search field.
3. Observe the MariaDB SQL error.
4. Capture the GET request and send it to Burp Intruder.
5. Test the payload below and compare response times.

## POC (Proof of Concept)
**Lab Address:** https://orders.pwnedbox.site/  
**Endpoint:** `/index.php` | **Method:** GET  
**Parameter:** `name_to_find`

**Payload:**
```sql
1'XOR(94102*if(now()=sysdate(),sleep(10),0))XOR'Z
```

**Observed Result:** MariaDB disclosed `index.php:121`; Intruder recorded approximately 10,410 ms compared with the 745 ms baseline.

## Screenshot Evidence
1. Proxy capture showing the search parameter.
<img width="1919" height="1034" alt="image" src="https://github.com/user-attachments/assets/3f3852f5-27fe-49a0-b36b-66831dc6f5a2" />

2. Browser displaying the MariaDB SQL error.
<img width="1205" height="966" alt="image" src="https://github.com/user-attachments/assets/00670780-e5b6-4012-92a5-c4dcc197c184" />

3. Intruder results showing the delayed response.
<img width="1862" height="1007" alt="image" src="https://github.com/user-attachments/assets/4cfb845b-edf2-4e1a-b28f-0c31e2e9359b" />


## Impact
- Database queries may be manipulated through search input.
- Sensitive information may be exposed or modified, depending on database permissions.

## Remediation
1. Use parameterized queries and prepared statements.
2. Validate search input server-side.
3. Avoid SQL string concatenation.
4. Apply least-privilege database permissions.
5. Disable detailed database errors in production.
