## Title
CodeShack - Race Condition in OTP Resend Limit Bypass

## Description
**Affected URL:** https://counter.pwnedbox.site/

The OTP resend functionality at `/resend.php` is vulnerable to a potential race condition. By sending multiple resend requests in parallel, the application processes multiple requests and sends verification-code emails despite the configured resend limit.

The server response indicates that the resend limit has been reached, but multiple verification-code emails were received in the test inbox. This suggests that concurrent requests may bypass the intended resend restriction.

## Steps to Reproduce
1. Open https://counter.pwnedbox.site/ and reach the OTP verification page.
2. Intercept the `POST /resend.php` request using Burp Suite.
3. Send the request to Repeater and create a group of parallel requests.
4. Send the requests simultaneously.
5. Check the server responses and the registered email inbox for multiple verification codes.

## POC (Proof of Concept)
**Lab Address:** https://counter.pwnedbox.site/

**HTTP Method:** POST

**Affected Endpoint:** `/resend.php`

**Request:**
```http
POST /resend.php HTTP/1.1
Host: counter.pwnedbox.site
Cookie: PHPSESSID=<valid-session>
Content-Length: 0
```

**Observed Response:**
```json
{
  "status": 200,
  "success": true,
  "message": "A new 6-digit verification code has been sent to your email.",
  "resend_count": 3,
  "remaining_resends": 0,
  "cooldown_seconds": 30
}
```

**Observed Result:**

Multiple parallel resend requests were submitted through Burp Suite Repeater. The response confirmed that the resend limit had been reached (`remaining_resends: 0`), while the TempMail inbox received multiple verification-code emails from CodeShack.

**Screenshot Evidence:**
1. OTP verification page and intercepted `POST /resend.php` request.
<img width="1916" height="979" alt="image" src="https://github.com/user-attachments/assets/22a01387-a665-46f1-ac9c-6b304fe85edc" />

2. Burp Repeater showing the successful response and resend limit values.
<img width="1914" height="1020" alt="image" src="https://github.com/user-attachments/assets/704d8057-dffe-4c6e-8bdd-527ccb464881" />

3. TempMail inbox showing multiple verification-code emails received.
<img width="1919" height="994" alt="image" src="https://github.com/user-attachments/assets/2a110f6a-b59b-4f68-8f62-8f16152e3c8e" />


## Impact
An attacker may exploit this race condition to bypass the intended OTP resend restriction, resulting in:

- Excessive OTP emails being sent to a victim.
- Email flooding and user inconvenience.
- Increased email delivery and application resource consumption.
- Abuse of the verification process through repeated concurrent requests.

## Remediation
1. Implement atomic server-side updates for OTP resend counters.
2. Enforce resend limits and cooldowns using concurrency-safe database transactions or locking.
3. Apply rate limiting per user, email address, session, and IP address.
4. Reject concurrent resend requests while a previous request is being processed.
