## Title

Time-Based Blind SQL Injection - Burger Palace

## Description

**Affected URL:** https://menu.pwnedbox.site/index.php

A Time-Based Blind SQL Injection vulnerability was identified in the `item_id` parameter of the Add Tags to Menu Item functionality. The application appears to process user-supplied input without properly validating or safely handling SQL queries. By injecting a SQL payload containing the `SLEEP()` function, an attacker can influence database query execution and identify the vulnerability through increased server response times.

## Steps to Reproduce

1. Visit https://menu.pwnedbox.site/ and navigate to the Restaurant Dashboard.
2. Locate the **Add Tags to Menu Item** functionality and submit the form with valid values.
3. Intercept the POST request to `/index.php` using Burp Suite.
4. Send the intercepted request to Burp Suite Repeater.
5. Identify the `item_id` parameter and inject the following SQL payload:

   `1 and (select(0)from(select(sleep(10)))a)-- -`

6. Send the modified request and observe the significant increase in server response time.

## POC (Proof of Concept)

**Lab URL:** https://menu.pwnedbox.site/index.php

**HTTP Method:** POST

**Vulnerable parameter:** `item_id`

**Additional parameters:**
- `method=add_menu_item_tags`
- `res_id=1111`
- `menu_id=10`

**Injected payload:**

`1 and (select(0)from(select(sleep(10)))a)-- -`

**Observed results:**

- HTTP response status: 200 OK.
- Response time: approximately 10,616 ms.
- Response length: 26,410 bytes.
- Response content: HTML containing the restaurant dashboard.

The approximately 10-second response delay demonstrates time-based SQL injection behavior in the `item_id` parameter.

## Screenshot Evidence

1. **Screenshot 1 – Vulnerable Parameter Identification:** Burp Proxy captures the POST request to `/index.php` containing the `add_menu_item_tags` method and the `res_id`, `menu_id`, and `item_id` parameters.
<img width="1907" height="1018" alt="image" src="https://github.com/user-attachments/assets/68d1fe36-ec24-47c4-a037-c7761dd06633" />


2. **Screenshot 2 – SQL Injection Confirmation:** Burp Suite Repeater demonstrates the injected SQL payload in the `item_id` parameter and records a response time of approximately 10,616 ms.
<img width="1919" height="1024" alt="image" src="https://github.com/user-attachments/assets/6d802e14-1b0c-4562-b096-2cf44376f1e9" />


## Impact

- It allows attackers to infer information from the database through time-based SQL injection.
- It potentially exposes sensitive database information.
- It may allow unauthorized database operations depending on database privileges and query context.
- It can compromise the confidentiality and integrity of application data.

## Remediation

- Use parameterized queries (prepared statements) instead of dynamically constructed SQL queries.
- Validate the `item_id` parameter and ensure it accepts only valid integer values.
- Avoid directly concatenating user-controlled input into SQL statements.
- Apply least-privilege permissions to the database application account.
- Disable detailed database error messages and implement secure error handling.
