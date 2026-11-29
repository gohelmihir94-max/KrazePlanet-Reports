## Title
Open Redirect - Tumblr

## Description
**Affected URL:** https://sso.pwnedbox.site/

The logout endpoint accepts a user-controlled destination through the `redirect_to` parameter. By modifying this parameter, an attacker can cause the application to redirect users to an external website instead of the expected destination.

This behaviour can be abused to create trusted-looking links that redirect users to potentially malicious websites.

## Steps to Reproduce
1. Open https://sso.pwnedbox.site/ and log in to the application.
2. Click the **Log out** button while Burp Suite Proxy is intercepting requests.
3. Capture the logout request and modify the `redirect_to` parameter.
4. Use the following value: `https://bing.com\@www.tumblr.com/dashboard`.
5. Forward the request and observe that the browser is redirected to Bing.

## POC (Proof of Concept)
**Lab Address:** https://sso.pwnedbox.site/

**HTTP Method:** GET

**Vulnerable Parameter:** `redirect_to`

**Payload:**
```text
https://bing.com\@www.tumblr.com/dashboard
```

**Request:**
```http
GET /?action=logout&redirect_to=https://bing.com\@www.tumblr.com/dashboard HTTP/1.1
Host: sso.pwnedbox.site
```

**Observed Result:**

The application accepts the modified `redirect_to` value during logout and redirects the browser to an external website (Bing), demonstrating an open redirect.

**Screenshot Evidence:**

1. Logged-in application showing the Log out button.
<img width="1913" height="971" alt="image" src="https://github.com/user-attachments/assets/5566426e-4cfc-4d15-8d57-7d2746214721" />

2. Burp Suite capturing the logout request containing the `redirect_to` parameter.
<img width="1919" height="1027" alt="image" src="https://github.com/user-attachments/assets/f8f2b848-55f9-4384-b137-616b585c35e6" />

3. Modified redirect URL containing the external destination.
<img width="1919" height="970" alt="image" src="https://github.com/user-attachments/assets/504bcaf8-1211-41f0-9a1c-34e93eb5d950" />

4. Browser showing the final redirect to Bing.
<img width="1918" height="982" alt="image" src="https://github.com/user-attachments/assets/707b3b44-6b36-4eb5-8e37-65efaa3ec542" />


## Impact
An attacker could exploit this vulnerability to redirect users through a trusted application domain to malicious websites.

- Phishing attacks using trusted application URLs.
- Redirecting users to fraudulent login pages.
- Increasing the credibility of malicious links and potentially facilitating credential theft.

## Remediation
1. Validate redirect destinations against a strict allowlist of trusted URLs.
2. Reject arbitrary external domains and malformed URL formats.
3. Use safe URL parsing and canonicalization
