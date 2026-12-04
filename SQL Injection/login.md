## Title

Time-Based Blind SQL Injection in Login

## Description

**Affected URL:** https://login.pwnedbox.site/

The login functionality appears vulnerable to Time-Based Blind SQL Injection through the `email` parameter. The application processes SQL injection input without proper validation, allowing database queries to be manipulated. A time-delay payload causes the server response to take significantly longer, indicating that injected SQL conditions may be executing on the database.

## Steps to Reproduce

1. Open the lab: https://login.pwnedbox.site/.
2. Navigate to the **Login** page.
3. Capture the login request using Burp Suite.
4. Send the request to Repeater and inject a time-delay SQL payload into the `email` parameter.
5. Send the modified request and observe the response time.
6. Compare the result with a normal request to identify the delay.

## POC (Proof of Concept)

**Lab Address:** https://login.pwnedbox.site/

**HTTP Method:** POST

**Vulnerable Parameter:** `email`

**Test Payload:**
```sql
' XOR(if(now()=sysdate(),sleep(10),0)) XOR 'Z
```

**Observed Result:**

The modified request produced a delayed response of approximately 12.5 seconds in Burp Suite, supporting the presence of a time-based SQL injection condition.

**Screenshot Evidence:**

1. Browser showing the MovieXchange login page with the lab address.
<img width="940" height="478" alt="image" src="https://github.com/user-attachments/assets/eaae5438-7765-43c5-966b-9e974f9c68ce" />

2. Burp Suite Repeater showing the injected SQL payload in the `email` parameter and the delayed response time.
<img width="940" height="501" alt="image" src="https://github.com/user-attachments/assets/cb842fb7-0d66-4ad7-ab17-fe9de61265fe" />

## Impact

- It may allow attackers to extract database information through time-based queries.
- It could expose sensitive application data, depending on database permissions.
- It may compromise the confidentiality of information stored in the database.

## Remediation

1. Use parameterized queries or prepared statements for database operations.
2. Validate user input on the server side.
3. Avoid constructing SQL queries using direct user input.
4. Apply least-privilege permissions to the database account.
