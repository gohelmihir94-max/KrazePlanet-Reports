## Title
XML External Entity (XXE) – Local File Disclosure

## Description
**Affected URL:** https://xml.pwnedbox.site/index.php

The XML search endpoint accepts user-controlled XML and resolves external entities. A crafted DOCTYPE with a local file URI makes the server read filesystem files. The supplied proof of concept retrieves `/etc/passwd`, confirming XXE-based local file disclosure.

## Steps to Reproduce
1. Visit the lab and submit a directory search.
2. Capture `POST /index.php` in Burp Proxy and send it to Repeater.
3. Replace the XML body with the payload below.
4. Reference `&payload;` inside `<name>` and send the request.
5. Check the JSON response: `name` contains entries from `/etc/passwd`.

## POC (Proof of Concept)
**Lab address:** https://xml.pwnedbox.site/  
**Endpoint:** `POST /index.php`  
**Payload:** `<!DOCTYPE foo [ <!ENTITY payload SYSTEM "file:///etc/passwd"> ]>` with `&payload;` inside `<name>`. The response disclosed local account records.

## Screenshot Evidence
1. **Screenshot 1:** Burp Proxy captures the XML POST request.
   <img width="1919" height="1018" alt="image" src="https://github.com/user-attachments/assets/4eb1c8f7-4f5c-447a-847d-4b380d8f09c2" />
  
2. **Screenshot 2:** Burp Repeater shows the XXE payload and `/etc/passwd` data in the response.
   <img width="1917" height="943" alt="image" src="https://github.com/user-attachments/assets/be18caaf-0fef-4213-9cf2-7f1b922bf08c" />


## Impact
- It allows attackers to read sensitive files accessible to the application.
- It may expose usernames, system information, configuration data, or secrets.
- It causes unauthorized information disclosure.

## Remediation
- Disable DTD processing and external entity resolution.
- Use a securely configured XML parser and reject unnecessary DOCTYPE declarations.
- Restrict application filesystem permissions to the minimum required.

