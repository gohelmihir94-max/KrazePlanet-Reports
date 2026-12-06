## Title

Time-Based Blind SQL Injection - Contact Form

## Description

**Affected URL:** https://stats.pwnedbox.site/index.php

A Time-Based Blind SQL Injection vulnerability was identified in the `message` parameter of the Contact Form functionality. The application processes user-supplied input without properly validating or safely handling SQL queries. By injecting a conditional time-delay SQL payload into the parameter, an attacker can influence database query execution and identify the vulnerability through differences in server response times.

## Steps to Reproduce

1. Visit https://stats.pwnedbox.site/ and navigate to the Contact Form.
2. Fill in the required fields and enter a message in the Message field.
3. Submit the form and intercept the POST request to `/index.php` using Burp Suite.
4. Send the intercepted request to Burp Intruder and configure the `message` parameter as the payload position.
5. Inject the following SQL payload into the `message` parameter:

   `1'XOR(94102*if(now()=sysdate(),sleep(10),0))XOR'Z`

6. Start the Intruder attack and observe the significant increase in response time for the injected payload.

## POC (Proof of Concept)

**Lab URL:** https://stats.pwnedbox.site/index.php

**HTTP Method:** POST

**Vulnerable parameter:** `message`

**Additional parameters:** `full_name`, `email`, `phone`, `service_inquiry`, `budget`, `timeline`

**Injected payload:**

`1'XOR(94102*if(now()=sysdate(),sleep(10),0))XOR'Z`

**Observed results:**

- Normal response time: approximately 576 ms.
- Injected response time: approximately 10,352 ms (Intruder).
- Repeater confirmation: approximately 11,965 ms.
- HTTP response status: 200 OK.
- Response content: MySQLi SQL exception disclosing an incorrect DOUBLE value and server-side PHP file path.

The approximately 10-second response delay demonstrates time-based SQL injection behavior. The additional MySQL error provides evidence of unsafe SQL handling.

## Screenshot Evidence

1. **Screenshot 1 – Vulnerable Parameter Identification:** Burp Proxy captures the POST request to `/index.php` and identifies the `message` parameter in the contact form submission.

<img width="1919" height="984" alt="image" src="https://github.com/user-attachments/assets/7bb656ba-d868-445e-8ed2-99f616fa9292" />


2. **Screenshot 2 – Intruder SQL Injection Confirmation:** Burp Intruder demonstrates the injected SQL payload and records a response time of approximately 10,352 ms compared with the normal response of approximately 576 ms.

<img width="1877" height="1013" alt="image" src="https://github.com/user-attachments/assets/172667aa-9717-4d33-b0a2-bee713b98427" />


3. **Screenshot 3 – Repeater Confirmation:** Burp Repeater confirms the approximately 11,965 ms response time and displays the MySQLi SQL exception.

<img width="1912" height="995" alt="image" src="https://github.com/user-attachments/assets/267a87f5-68b9-459a-b23f-ab4548518980" />


## Impact

- It allows attackers to infer information from the database through time-based SQL injection.
- It potentially exposes sensitive database information.
- It may allow unauthorized database operations depending on database privileges and query context.
- It can compromise the confidentiality and integrity of application data.

## Remediation

- Use parameterized queries (prepared statements) instead of dynamically constructed SQL queries.
- Validate the `message` parameter and apply appropriate input validation.
- Avoid directly concatenating user-controlled input into SQL statements.
- Apply least-privilege permissions to the database application account.
- Disable detailed database error messages and implement secure error handling.
