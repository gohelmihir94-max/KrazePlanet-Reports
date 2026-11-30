## Title
OTP Verification Bypass via Response Manipulation

## Description
**Affected URL:** https://verify.pwnedbox.site/

The email verification process appears to rely on the verification status returned to the client. By manipulating the verification response, an attacker may be able to bypass the frontend verification flow and access the application dashboard without completing the intended OTP verification.

The captured request contains an OTP value of `123456`, while the verification email displays `100937`. The subsequent response and dashboard screenshots demonstrate the apparent verification-flow bypass.

## Steps to Reproduce
1. Register a new account and receive the email verification OTP.
2. Submit an incorrect OTP while intercepting traffic in Burp Suite.
3. Inspect the response to `POST /?action=verify`.
4. Manipulate the verification response so the frontend receives a successful verification status.
5. Continue to the dashboard and observe the displayed Email Verified status.

## POC (Proof of Concept)
**Lab Address:** https://verify.pwnedbox.site/

**Affected Endpoint:** `/?action=verify`

**HTTP Method:** POST

**Captured Request:**
```http
POST /?action=verify HTTP/2
Host: verify.pwnedbox.site
Content-Type: application/json

{
  "email": "cosmicfalcon89933@patchsec.site",
  "otp": "123456"
}
```

**Displayed Email OTP:** `100937`

**Observed Response:**
```json
{
  "verify": true,
  "message": "Invalid OTP. Please try again."
}
```

**Observed Result:**
- The submitted OTP did not match the OTP displayed in the verification email.
- The response contained a `verify: true` status alongside an invalid OTP message.
- The final screenshot showed the application dashboard with an Email Verified indicator.

**Screenshot Evidence:**
1. Verification email displaying OTP `100937` and the intercepted OTP submission.
<img width="1919" height="1020" alt="image" src="https://github.com/user-attachments/assets/1f306903-cbfd-4c90-a736-cdec1426b3b5" />

2. Burp Suite showing the verification response.
<img width="1912" height="981" alt="image" src="https://github.com/user-attachments/assets/0a6e9f85-2bf6-4232-8a81-4ae8a0c5868e" />

3. Dashboard accessible with the Email Verified status.
<img width="958" height="1017" alt="image" src="https://github.com/user-attachments/assets/beb31588-4ee3-4cca-8e65-d929f92c771a" />


## Impact
If the frontend trusts a manipulated verification response, an attacker may bypass the intended email verification flow.

- Unauthorized access to the post-registration dashboard.
- Bypass of client-side email verification restrictions.
- Potential access to features intended only for verified accounts.

Backend verification bypass has not been independently established by the supplied evidence.

## Remediation
1. Validate OTPs and verification status exclusively on the server.
2. Never rely on client-controlled or client-modified verification responses for authorization.
3. Issue a server-side authenticated verification state only after successful OTP validation.
4. Enforce email verification on every protected backend endpoint.
5. Implement OTP expiration, attempt limits, and one-time-use validation.
