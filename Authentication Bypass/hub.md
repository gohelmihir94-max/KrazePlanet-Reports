## Title
JSON Response Manipulation Leads to Admin Authentication Bypass

## Description
**Affected URL:** https://hub.pwnedbox.site/

The administrator login process is vulnerable to client-side authentication bypass through HTTP response manipulation. After submitting login credentials, the application returns a JSON response containing the authentication status and user type.

By intercepting and modifying this response in Burp Suite, the application can be made to treat an unsuccessful login as a successful administrator login. The management console is then displayed with an administrator session.

## Steps to Reproduce
1. Open https://hub.pwnedbox.site/ and enter the login credentials.
2. Intercept the login request and response using Burp Suite.
3. Observe the original JSON response indicating an unsuccessful login.
4. Modify the response values to indicate successful authentication and forward it.
5. Observe that the Enterprise Management Console becomes accessible.

## POC (Proof of Concept)
**Lab Address:** https://hub.pwnedbox.site/

**HTTP Method:** POST

**Endpoint:** `/index.php`

**Submitted Request:**
```http
POST /index.php HTTP/2
Host: hub.pwnedbox.site
Content-Type: application/json

{
  "username": "admin",
  "password": "admin@123"
}
```

**Original Server Response:**
```json
{
  "status": "0",
  "user_type": ""
}
```

**Manipulated Response:**
```json
{
  "status": "1",
  "user_type": "true"
}
```

**Observed Result:**
After forwarding the modified response, the application displayed the Enterprise Management Console and showed an administrator session with full privileges.

**Screenshot Evidence:**
1. Administrator login page and intercepted login request.
<img width="1918" height="957" alt="image" src="https://github.com/user-attachments/assets/49a0165c-c9bf-436b-b7a5-31aa198b865a" />

2. Original response showing `status: "0"` and an empty `user_type`.
<img width="953" height="1023" alt="image" src="https://github.com/user-attachments/assets/0905e011-dcb7-4174-9961-10da7365d6aa" />

3. Modified response showing `status: "1"` and `user_type: "true"`.
<img width="1883" height="1012" alt="image" src="https://github.com/user-attachments/assets/5c6e2f99-2e94-4c3b-aabb-52a604e8fae7" />

4. Enterprise Management Console displayed after response manipulation.
<img width="1919" height="964" alt="image" src="https://github.com/user-attachments/assets/c683b27e-36f7-45f8-8ff2-20b622edf582" />


## Impact
An attacker may bypass the application's client-side authentication checks and gain access to the administrator interface.

- Unauthorized access to the administrator dashboard.
- Exposure of administrative information displayed in the console.
- Potential access to privileged management functionality if corresponding backend endpoints do not enforce authentication independently.

## Remediation
1. Perform authentication and authorization exclusively on the server side.
2. Never rely on client-controlled response values to establish an authenticated session.
3. Issue a secure server-side session only after successful credential validation.
4. Validate administrator privileges on every protected backend endpoint.
5. Reject unauthorized requests regardless of client-side interface state.
