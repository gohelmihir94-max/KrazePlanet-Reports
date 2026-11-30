## Title
Slack - Race Condition in Account Creation Survey (Unlimited Credits)

## Description
**Affected URL:** https://race-condition.pwnedbox.site/

The Account Setup Survey reward functionality is vulnerable to a race condition. By submitting multiple survey requests concurrently through Burp Suite Repeater, the application processes multiple submissions and credits the account repeatedly.

The expected reward is $100 per completed survey. However, the Billing History shows 10 separate survey completion entries, each crediting $100, resulting in a total balance of $1,000 instead of the expected $100.

## Steps to Reproduce
1. Log in to https://race-condition.pwnedbox.site/.
2. Complete the Account Setup Survey and intercept the `POST /survey.php` request using Burp Suite.
3. Send the request to Burp Repeater and create a group of duplicate requests.
4. Configure the requests to execute in parallel.
5. Send the group and open the Billing History page.
6. Observe the multiple survey credits.

## POC (Proof of Concept)
**Lab Address:** https://race-condition.pwnedbox.site/

**HTTP Method:** POST

**Affected Endpoint:** `/survey.php`

**Request:**
```http
POST /survey.php HTTP/2
Host: race-condition.pwnedbox.site
Cookie: PHPSESSID=<valid-session>
Content-Type: application/x-www-form-urlencoded

done=1&crumb=<value>&referral_options%5B%5D=Airport&referral_options%5B%5D=Radio&interest_options%5B%5D=Work+seamlessly+across+all+devices&interest_options%5B%5D=Improve+productivity&software_options%5B%5D=Google+Hangouts+Chat&software_options%5B%5D=Yammer&company_size=1-9&company_industry=Consumer+Goods
```

**Testing Method:**

Multiple duplicate survey requests were submitted concurrently using Burp Suite Repeater's parallel request group.

**Observed Result:**

- Expected reward: $100.
- Actual credited entries: 10.
- Credit per entry: $100.
- Total credited balance: $1,000.

The Billing History displays 10 separate `Survey completed` entries, each showing `Credited $100`.

**Screenshot Evidence:**
1. Burp Repeater showing the parallel `POST /survey.php` requests.
<img width="1919" height="1020" alt="image" src="https://github.com/user-attachments/assets/08520434-354c-400a-96e9-8fd9714196f8" />

2. Billing History showing 10 separate survey completion credits of $100 each.
<img width="1919" height="968" alt="image" src="https://github.com/user-attachments/assets/6e1a6b8f-4b2c-422a-83e5-b453812a6b37" />


## Impact
This vulnerability allows an authenticated user to exploit concurrent survey submissions to receive duplicate rewards.

- Unauthorized generation of additional account credits.
- Financial or promotional reward abuse.
- Potential business losses through repeated reward allocation.
- Abuse of the application's reward system.

## Remediation
1. Ensure each survey can be completed and rewarded only once per account.
2. Implement atomic database transactions for survey completion and credit allocation.
3. Add a unique constraint or idempotency mechanism to prevent duplicate reward records.
4. Enforce server-side validation and concurrency-safe reward processing.
