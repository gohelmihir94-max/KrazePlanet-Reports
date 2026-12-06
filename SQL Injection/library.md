## Title
Time-Based Blind SQL Injection - Book Search

## Description
**Affected URL:** https://library.pwnedbox.site/

The book search feature is vulnerable to time-based blind SQL injection through the `q` parameter. A conditional MySQL `SLEEP(10)` payload caused measurable delays. Intruder recorded approximately 10,323 ms, while Repeater showed 15,379 ms total response time. This indicates user input is being interpreted in a database query.

## Steps to Reproduce
1. Open the lab and submit a search.
2. Capture the GET request to `/index.php?q=`.
3. Send it to Burp Intruder.
4. Test the payload below in `q`.
5. Compare response times.

## POC (Proof of Concept)
**Lab Address:** https://library.pwnedbox.site/  
**Endpoint:** `/index.php?q=` | **Method:** GET  
**Parameter:** `q`

**Payload:**
```sql
1'XOR(94102*if(now()=sysdate(),sleep(10),0))XOR'Z
```

**Observed result:** Intruder recorded 10,323 ms; Repeater recorded 15,379 ms.

## Screenshot Evidence
1. Proxy capture showing the search request and `q`.
<img width="1919" height="1026" alt="image" src="https://github.com/user-attachments/assets/6f2c9262-564f-4bba-8edb-12ccfbc2b8ec" />

2. Intruder results showing the delay.
<img width="1903" height="998" alt="image" src="https://github.com/user-attachments/assets/d4e70cff-6047-47a1-af98-ac3e6aabff8e" />

3. Repeater showing the payload and response timing.
<img width="1919" height="1016" alt="image" src="https://github.com/user-attachments/assets/02e8d72b-91c8-4fbd-86b8-c2cefd14302d" />

## Impact
- Database queries may be manipulated through search input.
- Sensitive data may be exposed or modified, depending on database permissions.

## Remediation
1. Use parameterized queries.
2. Validate search input server-side.
3. Avoid SQL string concatenation.
4. Apply least-privilege database permissions.
5. Disable detailed database errors.
