## Title
Open redirect using checkout_url

## Description
**Affected URL:** https://myshopify.pwnedbox.site/

The application allows external URLs to be configured as redirect destinations through its URL Redirect functionality. The screenshots show the old path `/mihir` configured to redirect to `https://bing.com`.

A logout URL containing a user-controlled `return_url` parameter pointing to `https://checkout.shopify.com/mihir` was also tested. This behaviour may allow users to be redirected to external websites through application-related URLs.

## Steps to Reproduce
1. Log in to https://myshopify.pwnedbox.site/admin.
2. Navigate to the URL Redirect settings.
3. Add `/mihir` as the old path and `https://bing.com` as the redirect destination.
4. Save the redirect.
5. Test the logout URL with the `return_url` parameter and observe the resulting navigation.

## POC (Proof of Concept)
**Lab Address:** https://myshopify.pwnedbox.site/

**HTTP Method:** GET

**Parameter shown in the tested URL:** `return_url`

**Redirect configuration:**
```text
Old path: /mihir
Redirect to: https://bing.com
```

**Test URL:**
```text
https://myshopify.pwnedbox.site/account/logout?return_url=https://checkout.shopify.com/mihir
```

**Observed Result:**

The admin redirect configuration shows `/mihir` mapped to the external destination `https://bing.com`. The final browser screenshot shows navigation to Bing.

**Screenshot Evidence:**

1. Admin panel displaying the URL Redirect settings.
<img width="1919" height="976" alt="image" src="https://github.com/user-attachments/assets/611243a0-44c1-4711-8fe8-3fcb1481813d" />

2. `/mihir` configured with `https://bing.com` as its destination.
<img width="1919" height="978" alt="image" src="https://github.com/user-attachments/assets/096fd71d-1f57-4ec0-a88d-7c898ddfa386" />

3. Logout URL containing the `return_url` parameter.
<img width="1919" height="978" alt="image" src="https://github.com/user-attachments/assets/ae29c422-27c0-499e-a9d1-a89e8da30656" />

4. Browser displaying the external Bing website.
<img width="1919" height="967" alt="image" src="https://github.com/user-attachments/assets/1596ec46-666e-4a80-bbea-a1cd36567173" />



## Impact
If an attacker can influence redirect destinations, this behaviour could be abused for:

- Phishing attacks using links associated with the trusted application domain.
- Redirecting users to fraudulent websites.
- Increasing the credibility of malicious links and potentially facilitating credential theft.

## Remediation
1. Validate redirect destinations against a strict allowlist of trusted domains.
2. Reject arbitrary external URLs when processing redirect parameters.
3. Normalize and validate URLs before performing redirects.
4. Use a fixed internal destination after logout wherever possible.
