## Title
Authentication Bypass Leads to Complete Account Takeover

## Description
**Affected URL:** https://mtnbusiness.pwnedbox.site/

The login functionality at `/app/login` appears to accept a modified JSON request that changes the user-related parameters and sets the `gateway` value to `false`. The server returns a successful response containing the `attacker` account details, including its email, Advertiser role, and wallet balance.

Following the response, the application provides access to the MoMAD dashboard without displaying an authentication error. This indicates a potential weakness in the server-side authentication validation process.

## Steps to Reproduce
1. Navigate to https://mtnbusiness.pwnedbox.site/.
2. Intercept the login request using Burp Suite.
3. Inspect the JSON request body and the `params.updates` values.
4. Observe the `user` and `gateway` parameters.
5. Forward the request and inspect the server response.
6. Verify whether the application grants access to the returned account.

## POC (Proof of Concept)
**Lab Address:** https://mtnbusiness.pwnedbox.site/

**HTTP Method:** POST

**Affected Endpoint:** `/app/login`

**Request Parameters (as shown in Burp):**
```json
{
  "params": {
    "updates": [
      {
        "param": "user",
        "value": {
          "userEmail": "admin@gmail.com",
          "userPassword": "admin@123"
        },
        "op": "a"
      },
      {
        "param": "gateway",
        "value": false,
        "op": "a"
      }
    ]
  }
}
```

**Observed Result:**
- The server returned an account object with `"error": false`.
- The response contained the account name `attacker` and email `attacker@mtnbusiness.com`.
- The returned account had the `Advertiser` role.
- The dashboard displayed a wallet balance of ₦50,000.
- The application provided access to the advertiser dashboard.

**Screenshot Evidence:**
1. Burp Suite showing the intercepted `/app/login` request and its JSON parameters.
<img width="1918" height="965" alt="image" src="https://github.com/user-attachments/assets/39e21417-8d2f-4e2e-af4d-dbee1cb52cd0" />

2. Server response returning the `attacker` account details.
<img width="1919" height="979" alt="image" src="https://github.com/user-attachments/assets/2145f8f7-bed3-4c16-9768-607b11bdc7a1" />

3. Successful access to the MoMAD dashboard with the Advertiser role and ₦50,000 wallet balance.
<img width="957" height="967" alt="image" src="https://github.com/user-attachments/assets/01e6ca27-e2e0-47b6-8ec7-b76a91733cd4" />


## Impact
If authentication can be bypassed through manipulation of the login request, an attacker may gain unauthorized access to application accounts.

- Unauthorized access to user accounts.
- Exposure of account information and wallet balances.
- Unauthorized access to advertiser functionality.
- Potential account takeover if the weakness can be used to impersonate other users.

## Remediation
1. Enforce authentication and credential verification entirely on the server.
2. Never trust client-controlled authentication parameters or gateway flags.
3. Derive the authenticated user identity from a validated server-side session.
4. Enforce authorization checks for every protected endpoint.
5. Reject malformed or unexpected login request parameters and log suspicious authentication attempts.
