## Title
Open Redirect in the Path of Vend VDP

## Description
**Affected URL:** https://vendhq.pwnedbox.site/

The application is vulnerable to an open redirect through its URL path handling. By supplying a crafted path containing encoded backslashes and an external domain, the application responds with a redirect to the attacker-controlled destination. This allows users to be redirected from the trusted lab domain to an external website.

## Steps to Reproduce
1. Open https://vendhq.pwnedbox.site/.
2. Identify the URL path used for redirect testing.
3. Use Burp Suite Intruder to test redirect payload variations.
4. Send the crafted path containing encoded backslashes followed by `bing.com`.
5. Open the resulting URL and observe the redirect to Bing.

## POC (Proof of Concept)
**Lab Address:** https://vendhq.pwnedbox.site/

**HTTP Method:** GET

**Affected Component:** URL path

**Payload:**
```text
///%5c%5c%5c%5cbing%2ecom
```

**Crafted Request:**
```http
GET ///%5c%5c%5c%5cbing%2ecom HTTP/1.1
Host: vendhq.pwnedbox.site
```

**Observed Result:**

The server responds with `HTTP/2 302 Found` and a `Location` header containing the crafted external destination. Opening the resulting URL redirects the browser to Bing, confirming the open redirect.

**Screenshot Evidence:**

1. Vend homepage showing the highlighted entry point.
<img width="1919" height="956" alt="image" src="https://github.com/user-attachments/assets/62c2c8bc-c491-4eea-8ff0-76dff34f9690" />

2. Burp Suite Intruder configuration showing the payload list and path payload position.
<img width="1919" height="1040" alt="image" src="https://github.com/user-attachments/assets/964f6223-6024-404b-a391-a8bacaa402c5" />

3. Intruder results showing the crafted request, HTTP 302 response, and `Location` header.
<img width="1910" height="1016" alt="image" src="https://github.com/user-attachments/assets/9739f930-ea8d-4c03-be1c-3922ccaed631" />

4. Browser showing the crafted URL on the Vend lab domain.
<img width="1919" height="971" alt="image" src="https://github.com/user-attachments/assets/a7fc616a-19c4-4dec-8839-2a4fa706a149" />

5. Browser successfully redirected to Bing.
<img width="1915" height="979" alt="image" src="https://github.com/user-attachments/assets/f1d5bc7d-be86-4b12-b8e2-689d57879b8f" />


## Impact
An attacker could exploit this vulnerability to redirect users through the trusted application domain to malicious external websites.

- Phishing attacks using a trusted application URL.
- Redirecting users to fraudulent login pages.
- Increasing the credibility of malicious links and social engineering attacks.

## Remediation
1. Validate and normalize URL paths before processing redirects.
2. Reject external redirect destinations and encoded backslash variations.
3. Use an allowlist of permitted internal redirect destinations instead of accepting arbitrary paths.
