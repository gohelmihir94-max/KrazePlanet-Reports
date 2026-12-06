## Title

Time-Based Blind SQLi - Zomato

## Description

**Affected URL:** [https://rest.pwnedbox.site/](https://rest.pwnedbox.site/)

A time-based blind SQL injection vulnerability was identified in the outlet registration API. The vulnerability exists in the `saleslead` endpoint, where user-controlled input in the URL path is processed without proper SQL injection protection.

By injecting conditional SQL expressions containing `SLEEP()`, an attacker can cause measurable delays in server responses and potentially infer information from the underlying database.

## Steps to Reproduce

1. Visit [https://rest.pwnedbox.site/](https://rest.pwnedbox.site/) and navigate to the outlet registration form.

2. Enter registration details and submit the form with Burp Suite Proxy interception enabled.

3. Capture the PUT request to `/index.php?api/consumer/onboarding/saleslead/{ID}`.

4. Send the request to Burp Suite Intruder and configure the affected URL path parameter as the payload position.

5. Use the following time-based SQL injection payload:

   `XOR(if(now()=sysdate(),sleep(10),0))XOR`

6. Execute the Intruder attack and compare response times between normal and injected requests.

## POC (Proof of Concept)

- The normal requests returned responses in approximately 285–700 milliseconds.
- The injected request containing `SLEEP(10)` took approximately 10,259 milliseconds.
- The server returned HTTP `200 OK` despite the significant response delay.
- The consistent delay indicates possible time-based blind SQL injection.

## Screenshot Evidence

1. **Screenshot 1 – Intercepted Request:** Burp Suite captures the PUT request to the outlet registration API while submitting the registration form.
  <img width="1917" height="1034" alt="image" src="https://github.com/user-attachments/assets/620cd665-715c-4ff8-9147-477916807ca1" />

2. **Screenshot 2 – Time-Based SQL Injection:** Burp Suite Intruder demonstrates the injected `SLEEP(10)` payload and the approximately 10,259 ms response time, compared with normal requests.
  <img width="1870" height="1011" alt="image" src="https://github.com/user-attachments/assets/27e13961-ab3b-4fc0-8f7b-f87bf4e338fe" />

## Impact

- It allows attackers to potentially extract database information through time-based inference.
- It may expose sensitive customer and business registration information.
- It potentially allows unauthorized database operations, depending on database permissions.
- Repeated expensive queries may affect application availability.

## Remediation

- Use prepared statements and parameterized queries for all database operations.
- Validate and strictly restrict user input in URL path parameters.
- Avoid dynamically constructing SQL queries using untrusted input.
- Apply least-privilege permissions to database accounts.
- Implement query execution timeouts and database monitoring.


