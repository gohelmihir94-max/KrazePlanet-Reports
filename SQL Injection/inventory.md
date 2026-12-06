## Title
Time-Based Blind SQL Injection - Examination Results Form

## Description
**Affected URL:** https://inventory.pwnedbox.site/

The examination results form is vulnerable to SQL injection through the `roll_no` parameter. Submitting a single quote (`'`) triggers a MariaDB syntax error, exposing the backend file and line (`index.php:187`). Further Burp Suite Intruder testing with a conditional `SLEEP(10)` payload produced an approximately 10.3-second response delay, indicating time-based SQL injection.

## Steps to Reproduce
1. Open the lab and access the Examination Results form.
2. Enter `'` in the Roll Number field and submit.
3. Observe the MariaDB SQL error.
4. Capture the POST request and send it to Burp Intruder.
5. Test the payload below in `roll_no` and compare response times.

## POC (Proof of Concept)
**Lab Address:** https://inventory.pwnedbox.site/  
**Endpoint:** `/index.php` | **Method:** POST  
**Parameter:** `roll_no`

**Payload:**
```sql
a1'XOR(94102*if(now()=sysdate(),sleep(10),0))XOR'Z
```

**Request Body:**
```text
roll_no=a1'XOR(94102*if(now()=sysdate(),sleep(10),0))XOR'Z&class=XII&admit_card_id=sdasd&school_no=asdasd&mother_name=asdas&terms=on
```

**Observed Result:** MariaDB disclosed `index.php:187`; Intruder recorded approximately 10,292 ms.

## Screenshot Evidence
1. Proxy capture showing the vulnerable `roll_no` parameter.
<img width="1919" height="1020" alt="image" src="https://github.com/user-attachments/assets/c42bbae3-7794-4d32-999a-e8fbf9c15013" />

2. Browser displaying the MariaDB SQL error.
<img width="1917" height="969" alt="image" src="https://github.com/user-attachments/assets/7bd89b03-9489-43cc-86c5-17722e329479" />

3. Intruder results showing the delayed response.
<img width="1910" height="1009" alt="image" src="https://github.com/user-attachments/assets/51277f59-5d2a-49fd-8391-2c3588572dc2" />


## Impact
- Database queries may be manipulated.
- Sensitive database information may be exposed or modified, depending on database permissions.

## Remediation
1. Use parameterized queries and prepared statements.
2. Validate input server-side.
3. Avoid SQL query string concatenation.
4. Apply least-privilege database permissions.
5. Disable detailed database errors in production.
