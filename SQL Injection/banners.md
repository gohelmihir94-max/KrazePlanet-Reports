## Title

Time-Based Blind SQL Injection - Restaurant Banner API

## Description

**Affected URL:** [https://banners.pwnedbox.site/](https://banners.pwnedbox.site/)

A time-based blind SQL injection vulnerability was identified in the restaurant banner retrieval functionality. The vulnerability exists in the `res_id` parameter of the POST request, where user-controlled input appears to be processed without adequate SQL injection protection. By injecting a SQL expression containing `SLEEP()`, an attacker can introduce measurable server-side delays and potentially infer information from the underlying database through response-time analysis.

## Steps to Reproduce

1. Navigate to [https://banners.pwnedbox.site/](https://banners.pwnedbox.site/) and open the restaurant offers section.
2. Trigger the banner retrieval functionality and intercept the POST request using Burp Suite.
3. Identify the `res_id` parameter in the request body.
4. Send the request to Burp Suite Intruder and configure `res_id` as the payload position.
5. Inject a time-based SQL payload and observe the server response time.

## POC (Proof of Concept)

**Affected Endpoint:** `POST /index.php`

**Affected Parameter:** `res_id`

**Normal Value:**
`res_id=51`

**Injected Payload:**

```sql
51-SLEEP(10)
```

**Observed Results:**

- HTTP response status: 200 OK.
- Response time with injected payload: approximately 10,258 ms.
- Response returned `success: true` with restaurant banner information.

The approximately 10-second response delay indicates time-based SQL injection behavior.

## Screenshot Evidence

**Screenshot 1 – Intercepted Banner Request:** Shows the restaurant offers interface and the intercepted POST request highlighting the `res_id` and `city_id` parameters.
 <img width="1919" height="1018" alt="image" src="https://github.com/user-attachments/assets/cd88238d-6e19-44c0-8682-c173b8a09e1d" />


**Screenshot 2 – Intruder Results:** Shows the injected `SLEEP(10)` payload, approximately 10,258 ms response time, and the server response containing banner information.
<img width="1919" height="1008" alt="image" src="https://github.com/user-attachments/assets/7dde9484-01c9-459c-8581-8e8138d2d676" />


## Impact

- It allows attackers to potentially extract sensitive database information.
- It may expose confidential application and restaurant data.
- It allows unauthorized database operations depending on database privileges.
- It may affect application availability through resource-intensive queries.

## Remediation

- Use prepared statements and parameterized queries for database operations.
- Validate and sanitize the `res_id` parameter before processing.
- Avoid dynamically constructing SQL queries using user-controlled input.
- Apply least-privilege permissions to database accounts.
- Implement query timeouts and monitor suspicious database activity.

##
