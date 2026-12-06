## Title

Time-Based Blind SQL Injection - DoD Publications Management System

## Description

**Affected URL:** [https://publications.pwnedbox.site/](https://publications.pwnedbox.site/)

The application is vulnerable to Time-Based Blind SQL Injection in the `pub_group_id` parameter. SQL injection payloads were processed by the backend, resulting in approximately 10-second response delays. This indicates that user-controlled input is being incorporated into SQL queries without proper parameterization.

## Steps to Reproduce

1. Visit [https://publications.pwnedbox.site/](https://publications.pwnedbox.site/) and navigate to the Publications section.
2. Locate a publication group and click the **Move Papers** button.
3. Capture the GET request in Burp Suite and identify the `pub_group_id` parameter.
4. Send the request to Burp Intruder and test the parameter with time-based SQL injection payloads.
5. Observe that the injected `SLEEP(10)` payload causes an approximately 10-second response delay.

## POC (Proof of Concept)

**Affected parameter:** `pub_group_id`

**Test payload:**

```sql
CS-2019x' XOR(if(now()=sysdate(),(sleep(10)),0)) XOR 'x
```

**Observed result:**

- HTTP response status: 200 OK.
- Response time: approximately 10,237 ms.
- The injected SQL payload resulted in an approximately 10-second delay.
- Additional time-based payloads produced similar delayed responses.

## Screenshot Evidence

1. **Screenshot 1:** Original GET request showing the `pub_group_id` parameter.
<img width="1919" height="1017" alt="image" src="https://github.com/user-attachments/assets/e3b014ee-3c64-411f-b736-020f7ffc2676" />



2. **Screenshot 2:** Burp Intruder results showing the approximately 10-second response delay.
<img width="1911" height="1010" alt="image" src="https://github.com/user-attachments/assets/c9b72b0b-f789-4009-8a49-26c2fabf708d" />



## Impact

- It allows attackers to extract sensitive database information through time-based blind SQL injection.
- It potentially leads to unauthorized access to database contents.
- It allows attackers to manipulate database queries.
- It may compromise the confidentiality and integrity of application data.

## Remediation

- Use parameterized queries or prepared statements for all database operations.
- Validate and sanitize the `pub_group_id` parameter before processing.
- Avoid dynamically concatenating user-controlled input into SQL queries.
- Apply least-privilege permissions to the database account.
- Implement proper error handling to prevent database information disclosure.

