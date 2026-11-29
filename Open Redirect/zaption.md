## Title
Open redirect filter bypass

## Description
**Affected URL:** https://zaption.pwnedbox.site/logout

The logout endpoint accepts a user-controlled `returnTo` parameter. By supplying a crafted redirect URL with additional slashes, the redirect filter can be bypassed, causing the application to redirect users to an external website such as Bing.

## Steps to Reproduce
1. Open https://zaption.pwnedbox.site/ and log in to the application.
2. Capture the logout request using Burp Suite.
3. Send the request to Intruder and test URL variations in the `returnTo` parameter.
4. Use the crafted value `https://bing.com////` and observe the HTTP 302 response.
5. Open the resulting URL in a browser and verify that it redirects to Bing.

## POC (Proof of Concept)
**Lab Address:** https://zaption.pwnedbox.site/

**HTTP Method:** GET

**Vulnerable Parameter:** `returnTo`

**Payload:**
```text
https://bing.com////
```

**Request Parameter:**
```http
GET /logout?returnTo=/https%3a%2f%2fbing%2ecom%2f%2f%2f HTTP/2
Host: zaption.pwnedbox.site
```

**Observed Result:**

The server responds with HTTP `302 Found` and a `Location` header containing the crafted external destination. Opening the resulting URL redirects the browser to Bing, confirming the open redirect.

**Screenshot Evidence:**

1. Zaption homepage showing the logged-in account and Sign out option.
<img width="1919" height="974" alt="image" src="https://github.com/user-attachments/assets/3ca98acf-ca11-4b43-a61a-71d0a671f5eb" />

2. Burp Suite Intruder results showing multiple redirect payload variations returning HTTP 302 responses.
<img width="1906" height="1008" alt="image" src="https://github.com/user-attachments/assets/0ece1559-ca94-4bca-81d8-04e27feaa13f" />

3. Burp Suite request and response showing the crafted `returnTo` parameter and HTTP 302 `Location` header.
<img width="1912" height="1019" alt="image" src="https://github.com/user-attachments/assets/6019ea72-4709-43ad-b155-24b0e7baa3cd" />

4. Browser showing successful redirection to Bing.
<img width="1919" height="980" alt="image" src="https://github.com/user-attachments/assets/dbb23d14-1984-4de4-897b-b84df1e3eca4" />


## Impact
An attacker could exploit this vulnerability to redirect users to an attacker-controlled external website.

- Phishing attacks using a trusted application URL.
- Redirecting users to malicious websites.
- Increasing the credibility of fraudulent links.

## Remediation
1. Allow redirects only to trusted, predefined internal paths or approved domains.
2. Validate and normalize redirect destinations before processing them.
3. Reject external URLs and malformed URL variations, including slash-based bypass attempts.
