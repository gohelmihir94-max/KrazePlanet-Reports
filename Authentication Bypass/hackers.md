## Title
Email Verification code bypass in account registration process

## Description
**Affected URL:** https://hackers.pwnedbox.site/

The email verification process is vulnerable to OTP verification bypass. During account registration, the application sends the submitted email address and verification code to the `/api/verify/confirm` endpoint. The verification request containing the code `123456` receives a successful response from the server.

The application subsequently completes the registration process and provides access to the UPchieve dashboard with the email marked as verified.

## Steps to Reproduce
1. Open https://hackers.pwnedbox.site/ and complete the registration steps until email verification.
2. Enter the email address and submit the verification code `123456`.
3. Intercept the verification request using Burp Suite.
4. Forward the request and observe the server response.
5. Verify that registration completes and the dashboard displays the **Email verified** status.

## POC (Proof of Concept)
**Lab Address:** https://hackers.pwnedbox.site/

**HTTP Method:** POST

**Endpoint:** `/api/verify/confirm`

**Request:**
```http
POST /api/verify/confirm HTTP/2
Host: hackers.pwnedbox.site
Content-Type: application/json

{
  "email": "admin@gmail.com",
  "code": "123456"
}
```

**Server Response:**
```json
{
  "success": true,
  "message": "The verification code you entered is correct."
}
```

**Observed Result:**
- The verification request containing `123456` received a successful response.
- The application accepted the verification.
- Registration was completed successfully.
- The dashboard displayed the account with an **Email verified** status.

**Screenshot Evidence:**
1. Burp Suite showing the verification request with code `123456`.
<img width="1919" height="910" alt="image" src="https://github.com/user-attachments/assets/1d346df1-dd73-4143-a7ea-b3422beb2824" />

2. Burp Suite showing the successful verification response.
<img width="1918" height="1025" alt="image" src="https://github.com/user-attachments/assets/f4a3a4a0-9413-4b00-8d48-d2ab244f2e4b" />

3. UPchieve dashboard showing successful registration and the **Email verified** status.
<img width="1919" height="985" alt="image" src="https://github.com/user-attachments/assets/aeae8f0d-bf99-4556-9669-bf29d0d4f400" />


## Impact
An attacker may be able to bypass email verification during account registration.

- Create accounts without proving ownership of the submitted email address.
- Register accounts using email addresses belonging to other users.
- Circumvent email-based identity verification and associated account security controls.

## Remediation
1. Validate verification codes securely on the server.
2. Generate cryptographically random, unpredictable OTPs for each registration.
3. Bind each OTP to its intended email address and registration session.
4. Enforce OTP expiration and attempt limits.
5. Mark an email as verified only after successful server-side validation of the issued OTP.
