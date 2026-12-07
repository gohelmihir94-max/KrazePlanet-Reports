## Title
XML External Entity (XXE) – Local File Disclosure

## Description
**Affected URL:** https://register.pwnedbox.site/index.php

SecureVault accepts XML for vault items. Its parser processes a user-controlled external entity referencing `file:///etc/passwd`. The server reads the file and returns its contents in the JSON response, confirming XXE-based file disclosure.

## Steps to Reproduce
1. Open the lab and navigate to SecureVault.
2. Select **Add** and enter the item details.
3. Intercept `POST /index.php` in Burp Suite and send it to Repeater.
4. Add the external entity declaration from the POC and place `&payload;` inside `<site>`.
5. Send the request and inspect the JSON response for `/etc/passwd` contents.

## POC (Proof of Concept)
**Lab address:** https://register.pwnedbox.site/  
**Endpoint:** `POST /index.php`  
**Payload:** `<!DOCTYPE foo [ <!ENTITY payload SYSTEM "file:///etc/passwd"> ]>`; reference `&payload;` inside `<site>` in the `<vault_item>` XML.

## Screenshot Evidence
1. **Screenshot 1:** SecureVault item creation and intercepted XML request in Burp Proxy.
   <img width="1919" height="1019" alt="image" src="https://github.com/user-attachments/assets/9ca4360a-2e7d-481b-85b5-9f4cf5e7a365" />
  
2. **Screenshot 2:** Burp Repeater shows the XXE payload and `/etc/passwd` contents in the JSON response.
   <img width="1919" height="1018" alt="image" src="https://github.com/user-attachments/assets/8065f164-f338-4ac8-a484-1ca704394dbf" />


## Impact
- It allows attackers to read local files.
- It may expose system account details, configuration files, and application secrets.
- It causes unauthorized information disclosure.

## Remediation
- Disable DTD processing and external entity resolution.
- Reject DOCTYPE declarations and configure the XML parser securely.
- Apply least-privilege filesystem permissions.
- use Proper sanitization
