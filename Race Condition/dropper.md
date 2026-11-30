## Title
Hacker101 CTF - Race Condition in Flag Submission

## Description
**Affected URL:** https://dropper.pwnedbox.site/

The flag submission functionality is vulnerable to a race condition. By submitting the same valid flag through multiple concurrent HTTP requests to `/submit.php`, the application processes the submissions without properly enforcing atomic validation and reward allocation.

The expected reward for the flag is 1 point. However, concurrent submissions caused the application to award 9 points for the same flag, demonstrating that the duplicate-submission protection can be bypassed through race-condition testing.

## Steps to Reproduce
1. Log in to https://dropper.pwnedbox.site/ and navigate to the flag submission section.
2. Enter a valid flag and intercept the submission request using Burp Suite.
3. Send the request to Burp Repeater and create multiple identical requests.
4. Add the requests to a parallel request group and send them concurrently.
5. Check the resulting score on the CTF dashboard.

## POC (Proof of Concept)
**Lab Address:** https://dropper.pwnedbox.site/

**HTTP Method:** POST

**Affected Endpoint:** `/submit.php`

**Parameter:** `flag`

**Flag submitted:**
```text
FLAG^a1b2c3d4e5f6g7h8^
```

**Request:**
```http
POST /submit.php HTTP/2
Host: dropper.pwnedbox.site
Cookie: PHPSESSID=<valid-session>
Content-Type: application/x-www-form-urlencoded

flag=FLAG%5Ea1b2c3d4e5f6g7h8%5E
```

**Testing Method:**

Multiple identical flag-submission requests were configured in Burp Suite Repeater and sent concurrently using the parallel request group.

**Observed Result:**
- The expected reward for the flag was 1 point.
- After concurrent submissions, the dashboard displayed `9 / 1`.
- The application displayed the `Race Triggered` indicator.
- The application therefore awarded multiple points for a single flag.

**Screenshot Evidence:**
1. Initial flag submission intercepted in Burp Proxy.
<img width="1919" height="1012" alt="image" src="https://github.com/user-attachments/assets/11dc3205-260d-4618-9822-c2874f4d6144" />

2. Multiple concurrent submission requests configured in Burp Repeater.
<img width="1918" height="1025" alt="image" src="https://github.com/user-attachments/assets/28f763c1-f4e0-4b6d-aca1-fdc98f7aeaa7" />

3. CTF dashboard showing `9 / 1` and the `Race Triggered` indicator.
<img width="1901" height="985" alt="image" src="https://github.com/user-attachments/assets/bd83cd0a-f8fc-44de-982f-2ae5593d6972" />


## Impact
An attacker may exploit this race condition to receive more points than the intended reward for a single valid flag.

- Bypass the intended one-time flag submission restriction.
- Obtain duplicate points through concurrent requests.
- Manipulate CTF scores and potentially gain an unfair advantage in leaderboard rankings.
- Potentially reach point-based invitation thresholds earlier than intended.

## Remediation
1. Process flag validation and point allocation within a single atomic database transaction.
2. Enforce a unique database constraint on the combination of user ID and flag ID.
3. Check whether a flag has already been submitted before awarding points.
4. Ensure concurrent requests cannot process the same submission more than once.
5. Use idempotent submission handling to prevent duplicate rewards.
