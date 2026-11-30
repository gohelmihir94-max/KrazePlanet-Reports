## Title
Dust - Race Condition in Folder Creation (Folder Limit Bypass)

## Description
**Affected URL:** https://duststaff.pwnedbox.site/

The folder creation functionality is vulnerable to a race condition. By sending multiple concurrent requests to `/api/folders.php`, the application allows multiple folders to be created without correctly enforcing the configured folder limit.

The folder count increased from 9/10 to 18 items, demonstrating that concurrent requests can bypass the intended limit.

## Steps to Reproduce
1. Log in to https://duststaff.pwnedbox.site/ and open Knowledge → Folders.
2. Observe the initial folder count (9/10).
3. Intercept a folder creation request using Burp Suite.
4. Send multiple identical requests concurrently using Burp Repeater's parallel request group.
5. Refresh the folder list and observe that the folder count exceeds the limit.

## POC (Proof of Concept)
**Lab Address:** https://duststaff.pwnedbox.site/

**HTTP Method:** POST

**Affected Endpoint:** `/api/folders.php`

**Request:**
```http
POST /api/folders.php HTTP/1.1
Host: duststaff.pwnedbox.site
Content-Type: application/json
Cookie: PHPSESSID=<valid-session>

{
  "name": "hello",
  "description": "",
  "space_id": 5
}
```

**Testing Method:**

Multiple folder creation requests were submitted concurrently using Burp Suite Repeater.

**Observed Result:**
- Initial folder count: `9/10`
- Final folder count: `18`
- Multiple folders named `hello` were created.
- The application exceeded its configured folder limit.

**Screenshot Evidence:**
1. Initial folder count of 9/10 and intercepted `POST /api/folders.php` request.
<img width="1919" height="1023" alt="image" src="https://github.com/user-attachments/assets/40bf38fb-6639-4da8-a145-24103f0c70c3" />

2. Folder list showing 18 items, including multiple newly created `hello` folders.
<img width="1913" height="958" alt="image" src="https://github.com/user-attachments/assets/de1a6aab-546d-496d-a2fa-330ec81576dd" />


## Impact
An authenticated user may exploit this race condition to bypass folder creation limits.

- Create more folders than the permitted limit.
- Bypass application-level resource restrictions.
- Consume additional storage and database resources.
- Potentially affect application performance and resource availability.

## Remediation
1. Enforce folder limits on the server side.
2. Perform folder-count validation and insertion atomically within a database transaction.
3. Use appropriate row-level locking to prevent concurrent requests from bypassing the limit.
4. Enforce database constraints where applicable.
5. Reject folder creation requests once the configured limit is reached.
