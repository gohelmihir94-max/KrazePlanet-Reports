## Title
Time-Based Blind SQL Injection - Comment Submission

## Description
**Affected URL:** https://reviews.pwnedbox.site/

The comment feature is vulnerable to SQL injection through `comment`. A single quote (`'`) triggers a MariaDB syntax error, exposing `index.php:214`. Burp Suite Intruder testing with a conditional `SLEEP(10)` payload produced an approximately 10.9-second delay, indicating time-based SQL injection.

## Steps to Reproduce
1. Submit `'` in the comment field.
2. Observe the MariaDB error.
3. Capture the POST request and send it to Intruder.
4. Test the payload below in `comment`.
5. Compare response times.

## POC (Proof of Concept)
**Lab Address:** https://reviews.pwnedbox.site/  
**Endpoint:** `/index.php` | **Method:** POST  
**Parameters:** `action=post_comment`, `comment`

**Payload:**
```sql
0'XOR(if(now()=sysdate(),sleep(10),0))XOR'Z
```

**Request body:**
```text
action=post_comment&comment=0'XOR(if(now()=sysdate(),sleep(10),0))XOR'Z
```

**Observed result:** SQL error disclosed `index.php:214`; an Intruder response took approximately 10,896 ms.

## Screenshot Evidence
1. Comment submission form.
<img width="940" height="367" alt="image" src="https://github.com/user-attachments/assets/234bf884-f95e-4e22-a1c2-8a611d9275f4" />

2. Browser displaying the MariaDB SQL error.
<img width="940" height="326" alt="image" src="https://github.com/user-attachments/assets/cb2e9e5a-7411-4a30-8031-fdc7604c3e4c" />

3. Intruder payload results and response delay.
<img width="940" height="505" alt="image" src="https://github.com/user-attachments/assets/31ee194e-fa32-4cec-9ee7-9ee704346668" />

4. Repeater request and SQL error response.
<img width="940" height="500" alt="image" src="https://github.com/user-attachments/assets/53738502-a892-4056-8580-cbc8902f8028" />


## Impact
- Comment input may allow database query manipulation.
- Sensitive data may be exposed or modified, depending on database permissions.

## Remediation
1. Use parameterized queries and prepared statements.
2. Validate input server-side.
3. Disable detailed database errors.
4. Apply least-privilege database permissions.
5. Log errors securely without exposing implementation details.
