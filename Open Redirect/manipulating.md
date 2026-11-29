## Title
Open Redirect Vulnerability in OAuth Flow Leading to Potential Phishing Attack

## Description
**Affected URL:** https://manipulating.pwnedbox.site/

The OAuth authorization flow accepts an external URL through the `redirect_uri` parameter without properly restricting the destination. An attacker can provide `https://bing.com` as the redirect destination.

When a user initiates the OAuth flow and authorizes the application, the browser is redirected to the external domain with OAuth authorization parameters in the URL. This can be abused to redirect users to attacker-controlled websites and support phishing attacks.

## Steps to Reproduce
1. Open https://manipulating.pwnedbox.site/.
2. Click **Sign in with Lichess**.
3. Modify the OAuth authorization URL by setting `redirect_uri=https://bing.com`.
4. Observe that the Lichess authorization page displays Bing as the redirect destination.
5. Click **Authorize** and observe the browser redirect to Bing with `code` and `state` parameters.

## POC (Proof of Concept)
**Lab Address:** https://manipulating.pwnedbox.site/

**HTTP Method:** GET

**Affected Parameter:** `redirect_uri`

**Payload:**
```text
https://bing.com
```

**Crafted URL:**
```text
https://manipulating.pwnedbox.site/oauth/authorize?client_id=lichess4545&redirect_uri=https://bing.com
```

**Observed Result:**

The OAuth authorization page accepts `https://bing.com` as the redirect destination and displays it under "You will be redirected to". After clicking **Authorize**, the browser redirects to Bing with `code` and `state` parameters in the URL.

**Screenshot Evidence:**

1. Homepage showing the **Sign in with Lichess** entry point.
<img width="1919" height="973" alt="image" src="https://github.com/user-attachments/assets/19820358-cd45-47cb-a00f-79a1ddd9d907" />

2. OAuth authorization URL containing the external `redirect_uri`.
<img width="1919" height="971" alt="image" src="https://github.com/user-attachments/assets/85cda697-8e77-4e96-b81d-548e1d72a470" />


3. Consent page displaying `https://bing.com` as the redirect destination.
<img width="1915" height="962" alt="image" src="https://github.com/user-attachments/assets/76fa7e66-424d-4205-a506-faf2a2c37db3" />


4. Browser redirected to Bing with OAuth authorization parameters.
<img width="1919" height="968" alt="image" src="https://github.com/user-attachments/assets/69095535-c372-4733-89ca-24161e94a57a" />


## Impact
An attacker could exploit this weakness to redirect users through the trusted application domain to malicious external websites.

- Phishing attacks using trusted application URLs.
- Users may be redirected to fraudulent login pages.
- If authorization codes are delivered to an attacker-controlled redirect destination, they may be exposed and potentially misused, depending on OAuth client and PKCE protections.

## Remediation
1. Validate `redirect_uri` against an exact allowlist of pre-registered callback URLs.
2. Reject arbitrary external domains, wildcard matches, and URL parsing bypasses.
3. Ensure authorization codes are issued only to validated redirect URIs.
4. Use PKCE and securely validate OAuth authorization responses.
