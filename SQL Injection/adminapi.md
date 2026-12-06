## Title

Time-Based Blind SQLi - Acronis

## Description

**Affected URL:** [https://adminapi.pwnedbox.site/](https://adminapi.pwnedbox.site/)

A time-based blind SQL injection vulnerability was identified in the Acronis Admin Pages API. The vulnerability exists in the `search` parameter of the `/index.php?api/admin/pages` endpoint, where user-controlled input is processed without adequate SQL injection protection.

By injecting SQL expressions containing conditional `SLEEP()` functions, an attacker can cause measurable delays in server responses and potentially infer information from the underlying database.

## Steps to Reproduce

1. Open https://adminapi.pwnedbox.site/ and access the Acronis Admin Panel.
2. Navigate to the Pages section.
3. Intercept the search request using Burp Suite.
4. Send the request to Intruder and test the search parameter with time-based SQL injection payloads.
5. Compare normal and injected responses. The SLEEP(10) payload causes an approximately 10-second delay.

## POC (Proof of Concept)

- The normal request returned a response in approximately **703 milliseconds**.
- Injected requests containing `SLEEP(10)` returned responses in approximately **10,245–10,363 milliseconds**.
- The server returned HTTP `200 OK` for the tested requests.
- The approximately 10-second response delay demonstrates time-based SQL injection behavior.

**Observed response delay:** Approximately 10 seconds.

## Screenshot Evidence

1. **Screenshot 1 – Intercepted Search Request:** Shows the Acronis Admin Pages interface and the intercepted GET request containing the user-controlled `search` parameter.
   <img width="1919" height="1023" alt="image" src="https://github.com/user-attachments/assets/40504a03-25f4-4146-a3aa-5e23c9405093" />

     
2. **Screenshot 2 – Intruder Time-Based SQLi:** Shows the injected conditional `SLEEP(10)` payloads, with response times of approximately 10,277–10,363 milliseconds compared with the normal response of 703 milliseconds.
   <img width="1919" height="1014" alt="image" src="https://github.com/user-attachments/assets/9bc9343a-9944-4933-be3d-273bdbdeeff1" />

## Impact

- It allows attackers to potentially extract database information through time-based inference.
- It may expose sensitive administrative and application data.
- It potentially allows unauthorized database operations, depending on database permissions and query context.
- Repeated time-consuming queries may affect application availability.

## Remediation

- Use prepared statements and parameterized queries for all database operations.
- Validate and sanitize user input received through the `search` parameter.
- Avoid dynamically constructing SQL queries using untrusted input.
- Apply least-privilege permissions to database application accounts.
- Implement database query timeouts and monitor suspicious query activity.

##
