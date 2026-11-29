## Title
Open Redirect on Affirm

## Description
**Affected URL:** https://affirm.pwnedbox.site/

The application accepts a crafted URL path and responds with an HTTP redirect to an external destination. By requesting the path `//bing%2ecom`, the server returns a `302 Found` response with the `Location` header set to `//bing%2ecom`. This can redirect users from the application to an external website.

## Steps to Reproduce
1. Open https://affirm.pwnedbox.site/.
2. Capture the request using Burp Suite and send it to Intruder.
3. Test the redirect payload variations, including `//bing%2ecom`.
4. Observe the `302 Found` response and its `Location` header.
5. Open the crafted URL in a browser and verify the redirect to Bing.

## POC (Proof of Concept)
**Lab Address:** https://affirm.pwnedbox.site/

**HTTP Method:** GET

**Payload:**
```text
//bing%2ecom
```

**Request:**
```http
GET //bing%2ecom HTTP/2
Host: affirm.pwnedbox.site
```

**Observed Result:**

The server responds with `HTTP/2 302 Found` and the following redirect header:

```http
Location: //bing%2ecom
```

The browser subsequently reaches Bing, demonstrating the external redirect.

**Screenshot Evidence:**

1. Affirm homepage showing the original application.
<img width="1919" height="989" alt="image" src="https://github.com/user-attachments/assets/96a35d89-b3a6-47a9-90d2-e447fd55ba33" />

2. Burp Suite Intruder results and request/response showing the `302 Found` status and `Location: //bing%2ecom` header.
<img width="1900" height="1012" alt="image" src="https://github.com/user-attachments/assets/e028b52b-58c2-4811-b16f-2649e13ea24c" />

3. Browser showing the crafted URL path on the lab domain.
<img width="1919" height="978" alt="image" src="https://github.com/user-attachments/assets/8a176464-4df6-4af5-a3e3-7703977527cb" />

4. Browser displaying Bing after the redirect.
<img width="1919" height="974" alt="image" src="https://github.com/user-attachments/assets/b9131c33-cc08-499a-a78f-ead85e99aa90" />


## Impact
An attacker could exploit this behavior to redirect users to an external website.

- Phishing attacks using a trusted application URL.
- Redirecting users to malicious websites.
- Making fraudulent links appear more trustworthy.

## Remediation
1. Allow redirects only to predefined, trusted destinations.
2. Validate and normalize URL paths before processing redirects.
3. Reject protocol-relative URLs and malformed external redirect destinations.
