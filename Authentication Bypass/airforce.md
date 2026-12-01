## Title
Authentication bypass leads to Information Disclosure

## Description
**Affected URL:** https://airforce.pwnedbox.site/

The Harbor container registry application exposes an administrative dashboard containing project, repository, storage, and user information. The dashboard is displayed under the `admin` account.

The captured request to `/api/v2.0/users/current` returned HTTP 200 with the response `{"message":"Authorize"}`. The screenshots also show access to the dashboard, where information about projects and registry resources is visible. This may indicate an authentication or authorization weakness, but the exact bypass mechanism is not established by the available request and response evidence.

## Steps to Reproduce
1. Navigate to https://airforce.pwnedbox.site/.
2. Open Burp Suite and intercept the application's requests.
3. Inspect the request to `/api/v2.0/users/current` and its response.
4. Observe the Harbor dashboard displayed under the `admin` account.
5. Review the exposed project, repository, storage, and user information.

## POC (Proof of Concept)
**Lab Address:** https://airforce.pwnedbox.site/

**HTTP Method:** GET

**Affected Endpoint:** `/api/v2.0/users/current`

**Request:**
```http
GET /api/v2.0/users/current HTTP/2
Host: airforce.pwnedbox.site
```

**Observed Response:**
```http
HTTP/2 200 OK
Content-Type: application/json
```
```json
{
  "message": "Authorize"
}
```

**Observed Dashboard Information:**
- Account displayed: `admin`
- Projects: 6 (2 public, 4 private)
- Repositories: 148
- Storage used: 812 GB of 2 TB
- Users: 5 (2 admins)
- Project names and access levels are visible.

**Screenshot Evidence:**
1. Harbor login page and intercepted `/api/v2.0/users/current` request.
<img width="1919" height="1008" alt="image" src="https://github.com/user-attachments/assets/8a6b9de2-271b-4b28-a72e-af176539bed7" />

2. HTTP 200 response from `/api/v2.0/users/current`.
<img width="1919" height="1014" alt="image" src="https://github.com/user-attachments/assets/89c458bb-aa40-4ed3-8087-09fe82b37e55" />

3. Harbor dashboard displaying administrative project and registry information.
<img width="1918" height="976" alt="image" src="https://github.com/user-attachments/assets/ea9d503a-912a-428b-83cb-5b8abb48f1a0" />


## Impact
If unauthorized users can access the administrative dashboard, the vulnerability may
