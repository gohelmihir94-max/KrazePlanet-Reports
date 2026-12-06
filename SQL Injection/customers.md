## Title
Time-based Blind SQL Injection - MTN FutExpert

## Description
**Affected URL:** https://customers.pwnedbox.site/index.php

A Time-based Blind SQL Injection vulnerability was identified in the MTN FutExpert login functionality. The `phone_number` parameter accepts user-controlled input that appears to be processed without proper SQL query sanitization. By injecting conditional SQL expressions containing `SLEEP(10)`, the application produced a response delay of approximately 10 seconds, indicating a potential SQL injection vulnerability.

## Steps to Reproduce
1. Open https://customers.pwnedbox.site/ and navigate to the MTN FutExpert login page.
2. Enter any test phone number and PIN, then click **Continuar**.
3. Intercept the POST request to `/index.php` using Burp Suite.
4. Send the request to Intruder and configure the `phone_number` parameter as the payload position.
5. Test the following payload and compare response times with normal requests:

```sql
XOR(if(now()=sysdate(),sleep(10),0))XOR'Z
```

## POC (Proof of Concept)

**Affected Parameter:** `phone_number`

**HTTP Request:**
```http
POST /index.php HTTP/2
Host: customers.pwnedbox.site
Content-Type: application/x-www-form-urlencoded

phone_number=827XOR(if(now()=sysdate(),sleep(10),0))XOR'Z&pin=9595&submit=Continuar
```

**Observed Evidence:**
- Normal requests completed in approximately 1.1 seconds.
- The injected conditional SQL payload produced a response time of approximately 10,255 milliseconds.
- Intruder results demonstrated a significant response-time difference between normal and injected requests.

## Screenshot Evidence

1. **Screenshot 1:** Login functionality and intercepted POST request showing the `phone_number` parameter.
   <img width="1916" height="1024" alt="image" src="https://github.com/user-attachments/assets/11cd3d04-f81a-4f80-a146-caf23ccb4f45" />
  
2. **Screenshot 2:** Burp Suite Intruder results showing the approximately 10-second delay caused by the SQL injection payload.
   <img width="1877" height="1008" alt="image" src="https://github.com/user-attachments/assets/582118bc-68c6-49aa-9f80-9a059686f44e" />

    
## Impact
- It allows attackers to execute unauthorized database queries.
- It potentially leads to sensitive database information disclosure.
- It allows attackers to extract database information through time-based inference.

## Remediation
- Use parameterized queries and prepared statements instead of dynamically constructing SQL queries.
- Validate and sanitize the `phone_number` parameter on the server side.
- Avoid directly concatenating user-controlled input into SQL statements.
- Apply least-privilege permissions to the database account.
