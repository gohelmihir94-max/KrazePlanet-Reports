## Title
Free Trial Abuse via Request Replay and trial_days Tampering Grants Unlimited Pro Access

## Description
**Affected URL:** https://gigboard.pwnedbox.site/

The free trial activation functionality is vulnerable to client-side parameter tampering. The `/upgrade/trial` endpoint accepts the `plan` and `trial_days` parameters in the request body. By modifying these values to `plan=pro` and `trial_days=9999`, the application activates a Pro trial instead of enforcing the intended trial duration.

After submitting the modified request, the application displays a successful Pro trial activation message and provides access to the Pro analytics dashboard.

## Steps to Reproduce
1. Log in to https://gigboard.pwnedbox.site/ using a test account.
2. Navigate to the Upgrade page and click **Start 7-Day Free Trial**.
3. Intercept the `POST /upgrade/trial` request using Burp Suite.
4. Modify the request parameters to set `plan=pro` and `trial_days=9999`.
5. Forward the modified request and observe the Pro trial activation.
6. Navigate to the analytics dashboard and verify access to Pro features.

## POC (Proof of Concept)
**Lab Address:** https://gigboard.pwnedbox.site/

**HTTP Method:** POST

**Affected Endpoint:** `/upgrade/trial`

**Modified Request Parameters:**
```http
_csrf=<valid_csrf_token>
&plan=pro
&trial_days=9999
```

**Observed Result:**
- The modified request was submitted with `plan=pro` and `trial_days=9999`.
- The application displayed: `Your Pro trial has started. Enjoy all Pro features!`
- The account was upgraded to the Pro plan.
- The Seller Analytics dashboard became accessible.
- Pro features and analytics were displayed, including impressions, clicks, conversion rate, and account summary.

**Screenshot Evidence:**
1. Burp Suite showing the intercepted trial activation request with the modified `trial_days=9999` parameter.
<img width="1919" height="1023" alt="image" src="https://github.com/user-attachments/assets/4559f762-f175-4a6f-aac4-802041f67770" />

2. Pro trial activation confirmation and access to the Seller Analytics dashboard.
<img width="1919" height="974" alt="image" src="https://github.com/user-attachments/assets/067fc31c-3c62-4e7d-904e-ccc2c165effd" />


## Impact
An attacker may be able to manipulate trial activation parameters to obtain an extended Pro subscription without paying the intended subscription fee.

- Unauthorized access to paid Pro features.
- Abuse of promotional trial functionality.
- Potential financial and subscription revenue loss.
- Circumvention of the intended trial duration and subscription restrictions.

## Remediation
1. Enforce the subscription plan and trial duration on the server side.
2. Never trust client-supplied `plan` or `trial_days` values.
3. Assign trial duration using server-controlled configuration.
4. Enforce one-time trial eligibility and prevent repeated trial activation.
5. Validate subscription status and expiry on every request to Pro-only features.
