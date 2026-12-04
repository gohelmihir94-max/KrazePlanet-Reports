## Title

SQL Injection in Course ID Parameter

## Description

**Affected URL:** https://courses.pwnedbox.site/

The application is vulnerable to SQL Injection through the `id` parameter. User-controlled input is processed in database queries without proper validation. Testing confirmed MySQL-based error-based, time-based, and UNION-based SQL injection, allowing database information to be retrieved.

## Steps to Reproduce

1. Open the lab: https://courses.pwnedbox.site/?id=1
2. Capture the request using Burp Suite.
3. Identify the `id` parameter and send the request for SQLmap testing.
4. Run SQLmap against the vulnerable parameter.
5. Observe that SQLmap confirms SQL injection using multiple techniques.
6. Retrieve the available database names.

## POC (Proof of Concept)

**Lab Address:** https://courses.pwnedbox.site/

**HTTP Method:** GET

**Vulnerable Parameter:** `id`

**Test Command:**
```bash
sqlmap -u "https://courses.pwnedbox.site/?id=1" -p id --dbs
```

**Observed Result:**

SQLmap identified MySQL-based SQL injection through error-based, time-based, and UNION-based techniques. It successfully retrieved database names, including `KrazePlanet`, `KrazePlanet_DB`, `mysql`, and other application databases.

**Screenshot Evidence:**

1. Browser showing the affected course page with the `id` parameter.
<img width="940" height="480" alt="image" src="https://github.com/user-attachments/assets/b81af8cc-e44e-4eab-9a0e-60232449b7b0" />

2. Burp Suite showing the captured request and SQL injection test.
<img width="940" height="505" alt="image" src="https://github.com/user-attachments/assets/7aae3a62-b867-464f-8cf6-31adff6a3892" />

3. SQLmap output confirming the vulnerable parameter and detected injection techniques.
<img width="940" height="491" alt="image" src="https://github.com/user-attachments/assets/eb07ac84-7d85-496c-b58a-46811a9a97b0" />

4. SQLmap output displaying the retrieved database names.
<img width="940" height="487" alt="image" src="https://github.com/user-attachments/assets/f3c37d67-0ee1-4975-a1db-59c4e712802c" />


## Impact

- It allows attackers to retrieve database information.
- It may expose sensitive application data.
- It can potentially lead to unauthorized access to stored information.

## Remediation

1. Use parameterized queries or prepared statements.
2. Validate user input before database processing.
3. Apply least-privilege permissions to database accounts.
4. Avoid exposing detailed database errors to users.
