## Title

Server-Side Request Forgery (SSRF) - PDF Generator

## Description

**Affected URL:** https://print.pwnedbox.site/

The PDF Generator feature allows users to provide a URL from which the application fetches external content. The application does not properly restrict the destination or URL protocols, allowing an attacker to make server-side requests to external and potentially internal resources.

## Steps to Reproduce

1. Open the lab: https://print.pwnedbox.site/
2. Navigate to the **Invoices** section.
3. Locate the **Add External Content** feature.
4. Select **Company Logo** as the content type.
5. Enter a URL generated from Burp Collaborator in the URL field.
6. Click **Fetch & Preview**.
7. Open Burp Suite Collaborator and click **Poll now** to observe the DNS and HTTP interactions.
8. Intercept the request using Burp Suite or send it to Repeater.
9. Modify the `url` parameter to test an internal address, such as `http://127.0.0.1:22`.
10. Test an alternative protocol using `gopher://127.0.0.1:6379/_INFO` in the authorized lab environment.
11. Observe the application's response and the resulting Collaborator interactions.

## POC (Proof of Concept)

- Burp Collaborator received DNS and HTTP interactions after submitting the controlled URL.
<img width="1897" height="976" alt="image" src="https://github.com/user-attachments/assets/450d60a3-b81d-444d-9a18-72374aa8fea3" />

- The application accepted a request containing `http://127.0.0.1:22`.
<img width="1913" height="1011" alt="image" src="https://github.com/user-attachments/assets/2bf31e3b-08b1-48c0-b39c-6930952f0d85" />

- The application also accepted a request containing `gopher://127.0.0.1:6379/_INFO`.
<img width="1910" height="1008" alt="image" src="https://github.com/user-attachments/assets/034a5ad2-d811-431a-9e83-a990ef45adb9" />


The attached screenshots show the application, Burp Repeater requests and responses, and Burp Collaborator interactions.

## Impact

An attacker may exploit this functionality to make the application send requests to arbitrary external or internal destinations. This could expose internal services and sensitive system information that are not directly accessible from the internet. Depending on the application's network access and permissions, it may also allow interaction with internal services and potentially lead to further compromise of the environment.

## Remediation

- Restrict URL fetching to explicitly approved domains.
- Block requests to localhost, private IP ranges, and internal network addresses.
- Allow only HTTP and HTTPS protocols.
- Reject dangerous protocols such as `file://` and `gopher://`.
- Validate DNS resolution and destination IP addresses before making requests.
- Validate redirect destinations to prevent bypassing URL restrictions.
- Apply network-level restrictions to prevent access to sensitive internal services.
