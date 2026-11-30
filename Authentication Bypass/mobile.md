## Title
Phone OTP Bypass via Response Manipulation

## Description
**Affected URL:** https://mobile.pwnedbox.site/

The phone number verification process can apparently be bypassed through response manipulation. An incorrect OTP is submitted to the verification endpoint, but the response contains `"verify": true`. The application subsequently displays the phone number as verified and allows access to the dashboard.

This indicates that the frontend may be trusting the verification status returned by the response instead of independently enforcing verification on the server.

## Steps to Reproduce
1. Register an account and receive the OTP in the simulated SMS inbox.
2. Submit an incorrect OTP while intercepting the request in Burp Suite.
3. Intercept the response from `POST /?action=verify` and manipulate the verification status to `true`.
4. Forward the modified response.
5. Observe that the dashboard becomes accessible and displays **Number Verified**.

## POC (Proof of Concept)
**Lab Address:** https://mobile.pwnedbox.site/

**Affected Endpoint:** `/?action=verify`

**HTTP Method:** POST

**Captured Request:**
```http
POST /?action=verify HTTP/2
Host: mobile.pwnedbox.site
Content-Type: application/json

{
  "phone": "+919876543211",
  "otp": "123456"
}
```

**Actual OTP:** `027379`

**Observed Response:**
```json
{
  "verify": true,
  "message": "Incorrect OTP. Please try again."
}
```

**Observed Result:**
- The submitted OTP (`123456`) did not match the SMS OTP (`027379`).
- The verification response contained `"verify": true`.
- The application proceeded to the dashboard.
- The dashboard displayed the **Number Verified** status.
- Subsequent requests to `get_addresses` and `get_orders` were observed.

**Screenshot Evidence:**
1. SMS OTP and intercepted incorrect OTP request.
<img width="1919" height="978" alt="image" src="https://github.com/user-attachments/assets/aa41013b-ecfa-483d-802d-a9ab78603041" />

2. Burp Suite response showing the verification status.
<img width="1915" height="962" alt="image" src="https://github.com/user-attachments/assets/bb72486c-fe48-4698-9b46-230c21b0654e" />

3. Dashboard displaying the Number Verified status.
<img width="1913" height="956" alt="image" src="https://github.com/user-attachments/assets/ad334997-a98b-43cd-a88d-80f74569cd53" />


## Impact
An attacker may bypass the phone verification flow if the application trusts a manipulated client-side response.

- Unauthorized access to features requiring phone verification.
- Circumvention of phone ownership verification.
- Potential access to account functionality restricted to verified users.

## Remediation
1. Perform OTP validation exclusively on the server.
2. Never trust client-side verification flags or modified HTTP responses.
3. Maintain verification status in server-side session or account state.
4. Require server-side verification before allowing access to protected endpoints.
5. Implement OTP expiration, attempt limits, and one-time-use validation.
