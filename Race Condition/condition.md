## Title
Omise - Race Condition in Team Member Invitations

## Description
**Affected URL:** https://condition.pwnedbox.site/

The Team Member Invitation functionality is vulnerable to a race condition. By sending multiple concurrent requests to `/team/memberships.php` with the same email address, the application processes duplicate invitation requests instead of ensuring that only one invitation is created.

Although the application normally prevents an already-invited email address from being invited again, concurrent requests bypass this check and create multiple pending invitation records for the same email address.

## Steps to Reproduce
1. Log in to https://condition.pwnedbox.site/ and navigate to **Team & Access**.
2. Click **Invite Member**, enter an email address, and select the required permission.
3. Intercept the `POST /team/memberships.php` request using Burp Suite.
4. Send the request to Burp Repeater and create multiple duplicate requests.
5. Send the requests concurrently using a parallel request group.
6. Refresh the Team Members page and observe the duplicate pending invitations.

## POC (Proof of Concept)
**Lab Address:** https://condition.pwnedbox.site/

**HTTP Method:** POST

**Affected Endpoint:** `/team/memberships.php`

**Request:**
```http
POST /team/memberships.php HTTP/2
Host: condition.pwnedbox.site
Cookie: PHPSESSID=<valid-session>
Content-Type: application/x-www-form-urlencoded

authenticity_token=<token>&email=<same-email>&membership%5Badmin%5D=0&membership%5Btechnical%5D=1&commit=<value>
```

**Testing Method:**

Multiple requests containing the same email address were submitted concurrently using Burp Suite.

**Observed Result:**

- The application created multiple pending invitations for the same email address.
- The Team Members page displayed 10 duplicate pending invitation entries.
- All duplicate entries were assigned the Technical role.
- The application accepted concurrent requests despite the duplicate invitation restriction.

**Screenshot Evidence:**
1. Burp Suite showing the intercepted `POST /team/memberships.php` request and the successful invitation notification.
<img width="1912" height="1011" alt="image" src="https://github.com/user-attachments/assets/65f09ac1-d26f-4e09-b72e-373d76355d99" />

2. Team Members page showing multiple pending invitations for the same email address.
<img width="1913" height="971" alt="image" src="https://github.com/user-attachments/assets/1a94f42c-3f31-4dd5-b56e-e72458fca9d7" />


## Impact
This vulnerability allows an authenticated user with invitation permissions to create duplicate team invitation records.

- Multiple invitation emails may be dispatched to the same recipient.
- Unauthorized duplication of team invitation records.
- Potential email and application resource abuse.
- Increased administrative overhead when managing team members.

## Remediation
1. Enforce a unique constraint for pending invitations based on the account and email address.
2. Perform duplicate-invitation checks and record creation inside an atomic database transaction.
3. Implement concurrency-safe server-side validation.
4. Use idempotency controls to prevent duplicate processing of simultaneous requests.
