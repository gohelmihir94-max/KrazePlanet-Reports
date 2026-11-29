## Title
Open Redirect in Logout & Login

## Description
**Affected URL:** https://expedia.pwnedbox.site/

The application is vulnerable to an Open Redirect through the `logout` parameter. The parameter accepts an external URL, allowing an attacker to provide a destination such as `https://bing.com`. When the crafted URL is opened, the browser is redirected from the trusted application domain to the external website.

The demonstrated behavior confirms the redirect through the `logout` parameter. The `login` parameter has not been independently tested in the provided evidence.

## Steps to Reproduce
1. Open the following crafted URL in your browser:

   `https://expedia.pwnedbox.site/?logout=https://bing.com`
2. Allow the page to process the request.
3. Observe that the browser redirects to Bing.

## POC (Proof of Concept)

**Lab Address:** https://expedia.pwnedbox.site/

**HTTP Method:** GET

**Vulnerable Parameter:** `logout`

**Payload:**
```text
https://bing.com
```

**Crafted URL:**
```text
https://expedia.pwnedbox.site/?logout=https://bing.com
```

**Observed Result:**

The application redirects the browser to `https://www.bing.com/`, demonstrating that an external destination can be supplied through the `logout` parameter.

**Screenshot Evidence:**
1. Browser address bar showing the crafted URL with `logout=https://bing.com`.
<img width="1919" height="969" alt="image" src="https://github.com/user-attachments/assets/054b9006-b580-4362-b5ef-2c24644a0a63" />

2. Browser showing the external Bing website after the redirect.
<img width="1919" height="975" alt="image" src="https://github.com/user-attachments/assets/a0646a0c-42c4-4c7e-91f7-b488d663b6f9" />


## Impact

- It allows attackers to redirect users from a trusted application domain to malicious or phishing websites.
- It may facilitate credential theft and social engineering by making malicious links appear to originate from a trusted domain.
- It can damage the application's reputation and user trust.
- If abused in authentication-related workflows, it may increase the risk of phishing attacks targeting users during login or logout.

## Remediation

1. Validate redirect destinations against a strict allowlist of trusted domains.
2. Reject arbitrary external URLs supplied through the `logout` and `login` parameters.
3. Use predefined internal paths or relative URLs for login and logout redirects.
4. Normalize and validate redirect destinations before processing them, and use a safe default destination when validation fails.
