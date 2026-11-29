## Title
Open Redirect on HackerOne Events

## Description
**Affected URL:** https://hackevents.pwnedbox.site/

The application contains an open redirect vulnerability in the `/redirect` endpoint through the `url` parameter. The application accepts an external destination without proper validation and responds with an HTTP 302 redirect to the supplied domain. This allows an attacker to redirect users from the trusted lab domain to an external website.

## Steps to Reproduce
1. Open https://hackevents.pwnedbox.site/.
2. Navigate to the highlighted speaker profile link.
3. Intercept the redirect request and identify the `url` parameter.
4. Replace its value with an external destination such as Bing.
5. Open the crafted URL and observe the redirect to Bing.

## POC (Proof of Concept)
**Lab Address:** https://hackevents.pwnedbox.site/

**HTTP Method:** GET

**Affected Endpoint:** `/redirect`

**Vulnerable Parameter:** `url`

**Payload:**
```text
https%3a%2f%2fbing%2ecom
```

**Request:**
```http
GET /redirect?url=https%3a%2f%2fbing%2ecom HTTP/2
Host: hackevents.pwnedbox.site
```

**Observed Result:**

The server responds with `HTTP/2 302 Found` and the response header:

```http
Location: https://bing.com
```

The browser is redirected from the lab domain to Bing, confirming the open redirect vulnerability.

**Screenshot Evidence:**

1. HackerOne Events lab homepage showing the highlighted speaker profile link.
<img width="1919" height="986" alt="image" src="https://github.com/user-attachments/assets/2210b59e-927d-46e2-babd-cf860e499374" />

2. Burp Suite Intruder results and request/response showing HTTP 302 and `Location: https://bing.com`.
<img width="1900" height="996" alt="image" src="https://github.com/user-attachments/assets/ab91ef81-c81a-4c03-a3da-aa241465a107" />

3. Browser showing the crafted redirect URL on the lab domain.
<img width="1920" height="1011" alt="image" src="https://github.com/user-attachments/assets/d36d3e34-ca2a-49bf-a6b0-4299eea2dfc0" />

4. Browser displaying Bing after the redirect.
<img width="1918" height="1000" alt="image" src="https://github.com/user-attachments/assets/63835f5d-d14d-437f-9318-58c51b97e5ca" />


## Impact
An attacker could exploit this vulnerability to redirect users to malicious external websites.

- Phishing attacks using a trusted application domain.
- Redirecting users to fraudulent login pages.
- Increasing the credibility of malicious links and social engineering attacks.

## Remediation
1. Validate redirect destinations against a strict allowlist of trusted domains.
2. Reject arbitrary external URLs and untrusted redirect destinations.
3. Prefer relative paths for internal redirects instead of accepting user-controlled URLs.
