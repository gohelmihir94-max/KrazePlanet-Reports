## Title
Admin Authentication Bypass Lead to Admin Account Takeover

## Description
**Affected URL:** https://adminpanel.pwnedbox.site/

The administrator login flow is vulnerable to response manipulation. After submitting the login request, the application returns a JSON response containing a `status` value. By modifying the response from an unsuccessful authentication state to a successful state using Burp Suite, the application grants access to the UPS Administration Portal without establishing that the credentials were successfully authenticated by the server.

Following the response modification, the application displays the administrator dashboard, including shipment reports and customer Personally Identifiable Information (PII).

## Steps to Reproduce
1. Open https://adminpanel.pwnedbox.site/ and submit the login form.
2. Intercept the login request and response using Burp Suite.
3. Modify the JSON response from `"status": false` to `"status": true`.
4. Forward the modified response to the browser.
5. Observe that the UPS Admin Panel dashboard becomes accessible and displays administrative information.

## POC (Proof of Concept)
**Lab Address:** https://adminpanel.pwnedbox.site/

**HTTP Method:** POST

**Endpoint:** `/index.php?action=login`

**Submitted Request:**
```http
POST /?action=login HTTP/2
Host: adminpanel.pwnedbox.site
Content-Type: application/json

{
  "UserName": "admin",
  "Password": "admin@123"
}
```

**Manipulated JSON Response:**
```json
{
  "status": true
}
```

**Observed Result:**
- The login response was modified in Burp Suite.
- The application accepted the modified authentication state.
- The UPS Admin Panel dashboard became accessible.
- The dashboard displayed shipment reports, tracking numbers, pickup and return locations, and customer PII.
- Administrative navigation options, including Shipments, Reports, Process Return, Users, and Settings, were visible.

**Screenshot Evidence:**
1. Administrator login page and intercepted login request.
<img width="1919" height="976" alt="image" src="https://github.com/user-attachments/assets/7da59198-c8f1-4b51-8407-e5a2b8283eb3" />

2. Modified response showing `"status": true`.
<img width="1919" height="984" alt="image" src="https://github.com/user-attachments/assets/ad954ea4-ec5f-4b35-97c0-2926630ec0a6" />

3. Admin dashboard displaying shipment reports and customer PII.
<img width="1911" height="910" alt="image" src="https://github.com/user-attachments/assets/89c76477-3333-443c-842a-370b612c2cb9" />


## Impact
An attacker may bypass the application's client-side authentication checks and gain unauthorized access to the administrator interface.

- Exposure of shipment information and customer PII displayed in the dashboard.
- Unauthorized access to administrative interface functionality.
- Potential unauthorized management of shipments, users, and other administrative resources if corresponding backend endpoints lack independent authorization checks.

## Remediation
1. Perform authentication and authorization validation exclusively on the server.
2. Never trust client-side response values to establish an authenticated session.
3. Create a secure server-side session only after successful credential verification.
4. Enforce role-based authorization on every administrative backend endpoint.
5. Require server-side authentication for sensitive operations and access to customer PII.
