## Title
Open Redirect via "next" parameter in third-party authentication

## Description
**Affected URL:** https://immediately.pwnedbox.site/

The login functionality contains an open redirect vulnerability through the `next` parameter. The parameter controls the destination after authentication. By modifying its value to an external URL, an attacker can cause users to be redirected to an external website instead of the intended application page.

## Steps to Reproduce
1. Open https://immediately.pwnedbox.site/.
2. Click **Sign in to start translating**.
3. Observe that the login URL contains the `next=/dashboard` parameter.
4. Modify the parameter to `next=////bing.com`.
5. Complete the sign-in process and observe that the browser redirects to Bing.

## POC (Proof of Concept)
**Lab Address:** https://immediately.pwnedbox.site/

**HTTP Method:** GET

**Affected Endpoint:** `/accounts/login/`

**Vulnerable Parameter:** `next`

**Payload:**
```text
////bing.com
```

**Crafted URL:**
```text
https://immediately.pwnedbox.site/accounts/login/?next=////bing.com
```

**Observed Result:**

After authentication, the application redirects the browser to Bing instead of the intended internal dashboard. This confirms that the `next` parameter accepts an external redirect destination without adequate validation.

**Screenshot Evidence:**

1. Weblate homepage showing the highlighted sign-in button.
<img width="1885" height="970" alt="image" src="https://github.com/user-attachments/assets/0e93d263-eedc-41d0-8d0d-f0521dab45ef" />

2. Login page showing the original `next=/dashboard` parameter.
<img width="1919" height="1022" alt="image" src="https://github.com/user-attachments/assets/38130a36-3549-4672-9fec-82b108f804ea" />

3. Login page with the modified `next=////bing.com` parameter.
<img width="1919" height="997" alt="image" src="https://github.com/user-attachments/assets/696c7c79-9937-4b32-ace5-c8fe08537c6a" />

4. Browser displaying Bing after the redirect.
<img width="1919" height="979" alt="image" src="https://github.com/user-attachments/assets/382049e9-903f-42c4-8cd0-89eed51e3296" />


## Impact
An attacker could exploit this vulnerability to redirect users through the trusted application domain to malicious external websites.

- Phishing attacks using a trusted application URL.
- Redirecting users to fraudulent login pages.
- Increasing the credibility of malicious links and social engineering attacks.

## Remediation
1. Validate redirect destinations against a strict allowlist of trusted internal paths.
2. Reject external URLs and protocol-relative redirect values.
3. Use safe relative paths for post-authentication redirects instead of accepting arbitrary user-controlled destinations.
