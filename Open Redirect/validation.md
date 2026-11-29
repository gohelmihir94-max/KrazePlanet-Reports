## Title
Open Redirect login account

## Description
**Affected URL:** https://validation.pwnedbox.site/

The application accepts a user-controlled redirect destination through the `redir` parameter. A crafted URL containing an external destination redirects the browser to Bing instead of restricting navigation to the application. This can be abused to redirect users to untrusted websites through a trusted application URL.

## Steps to Reproduce
1. Open the validation lab.
2. Access the crafted URL using the `redir` parameter and an external destination.
3. Observe the Slack sign-in page displayed by the application.
4. Verify that the browser is redirected to Bing.

## POC (Proof of Concept)
**Lab Address:** https://validation.pwnedbox.site/

**HTTP Method:** GET

**Affected Parameter:** `redir`

**Payload:**
```text
/%2f%2f%2f%2fbing%2ecom
```

**Observed Result:**

The crafted URL uses the `redir` parameter with an encoded external destination. The browser subsequently navigates to Bing, confirming the external redirect.

**Screenshot Evidence:**

1. Browser showing the validation lab URL with the crafted `redir` parameter and the Slack sign-in page.
<img width="1919" height="976" alt="image" src="https://github.com/user-attachments/assets/90292aa4-d619-46cd-b1ca-236865df784b" />

2. Browser displaying Bing after the redirect.
<img width="1918" height="982" alt="image" src="https://github.com/user-attachments/assets/f4bb752a-b49b-429b-acff-d6882a8004b4" />


## Impact
An attacker could exploit this behavior to redirect users to attacker-controlled websites.

- Phishing attacks using a trusted application URL.
- Redirecting users to malicious websites.
- Increasing the credibility of fraudulent links.

## Remediation
1. Validate redirect destinations against a strict allowlist of trusted URLs.
2. Reject protocol-relative URLs, encoded external destinations, and untrusted domains.
3. Use safe relative paths for internal redirects instead of accepting arbitrary URLs.
