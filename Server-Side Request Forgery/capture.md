## Title
SSRF - LinkSnap URL Preview

## Description

**Affected URL:** https://capture.pwnedbox.site/

The LinkSnap URL preview feature fetches user-supplied URLs from the server to generate previews. Insufficient URL validation allows user-controlled destinations to trigger server-side requests, potentially leading to Server-Side Request Forgery (SSRF).

## Steps to Reproduce

**Lab Address:** https://capture.pwnedbox.site/

1. Open https://capture.pwnedbox.site/ and navigate to **Compose**.
2. Enter any text in the post content field.
3. Enter a Burp Collaborator URL in the **Link URL** field.
4. Click **Generate Preview**.
5. Open Burp Collaborator and observe the incoming DNS and HTTP interactions.
6. Capture the preview request in Burp Suite and send it to Repeater.
7. Replace the `url` parameter with:

   ```text
   http://localhost/admin
   ```

8. Send the modified request and inspect the response.

## POC (Proof of Concept)

- **Screenshot 1:** LinkSnap Compose page showing the user-controlled Link URL field.

<img width="1720" height="1000" alt="image" src="https://github.com/user-attachments/assets/bc55f2c4-9215-4434-bcd7-ecf457a2f6fd" />

- **Screenshot 2:** Burp Collaborator showing incoming DNS and HTTP interactions.

<img width="1919" height="1014" alt="image" src="https://github.com/user-attachments/assets/38f69747-28d8-4bb9-b817-039320ca5829" />

- **Screenshot 3:** Burp Repeater showing the request to `http://localhost/admin` and the server response.

  <img width="1902" height="912" alt="image" src="https://github.com/user-attachments/assets/3c062286-bf3a-4d17-aaa1-0c7ce12c846f" />


## Impact

It allows attackers to make server-side requests to attacker-controlled destinations. Depending on the server's network configuration, this may allow interaction with internal services and localhost endpoints that are not directly accessible from the internet.

It potentially exposes sensitive internal resources and information, which may help attackers identify further attack opportunities within the application's infrastructure.

## Remediation

- Validate user-supplied URLs before making server-side requests.
- Allow only HTTP and HTTPS schemes.
- Block localhost, private IP ranges and internal network destinations.
- Validate destination IP addresses after DNS resolution.
- Restrict redirects to prevent access to internal destinations.
