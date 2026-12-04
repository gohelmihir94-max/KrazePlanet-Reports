## Title
Port-Based Timing Attack - Internal Port Discovery

## Description
**Affected URL:** https://scanner.pwnedbox.site/

The health-check functionality accepts a user-controlled URL and performs backend connection checks. By changing the destination port and comparing response times, an attacker may be able to infer information about services running on internal network ports. This can expose details about the application's internal network infrastructure.

## Steps to Reproduce
1. Open https://scanner.pwnedbox.site/.
2. Navigate to **Run Health Check**.
3. Enter a test URL and click **Check Now**.
4. Capture the request using Burp Suite.
5. Send the request to Intruder.
6. Set the destination port as the payload position.
7. Test different ports, such as `21`, `22`, `53`, `80`, and `110`.
8. Compare response times in the Intruder results.

## POC (Proof of Concept)
Example request parameter:

```http
url=http://127.0.0.1:53&health_check=1
```

Burp Intruder results demonstrate response-time variations across tested ports. Burp Collaborator also received an external interaction during testing.

<img width="1728" height="1000" alt="image" src="https://github.com/user-attachments/assets/6de2eda6-36b5-441d-a061-2a56e22aa4cd" />

<img width="1918" height="1010" alt="image" src="https://github.com/user-attachments/assets/a7daef12-4a99-4eba-8e2e-ea55b9a6e1f3" />

<img width="1889" height="1014" alt="image" src="https://github.com/user-attachments/assets/695e07fd-362c-43f9-80ae-8436b14b2d28" />

## Impact
An attacker may use timing differences to infer internal port accessibility, exposing information about internal services and network infrastructure.

## Remediation
- Allowlist approved destination URLs and ports.
- Block localhost and private IP ranges.
- Validate user-supplied URLs.
- Apply consistent connection timeouts.
- Avoid exposing detailed connection errors and timing information.
