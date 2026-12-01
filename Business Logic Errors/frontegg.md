## Title
Bypassing the block of Security Domain Restriction and normally invite blocked domains with special characters “ī”

## Description
**Affected URL:** https://frontegg.pwnedbox.site/index.php?action=invite

The application implements an organization-level email domain restriction to prevent invitations to blocked domains such as `yopmail.com`. However, this restriction can be bypassed by replacing the normal `i` character with the Unicode character `ī` (U+012B).

Using the modified email address `admin@yopmaīl.com`, the application accepts the invitation despite the configured domain restriction.

## Steps to Reproduce
1. Log in and navigate to the Invite Users page.
2. Submit `admin@yopmail.com` and observe that the invitation is blocked.
3. Replace `i` with `ī`, creating `admin@yopmaīl.com`.
4. Submit the modified email address and observe the successful invitation message.

## POC (Proof of Concept)
**Lab Address:** https://frontegg.pwnedbox.site/

**Affected Functionality:** User invitation and organization email domain restriction.

**Restricted Domain:** `yopmail.com`

**Original Email:**
```text
admin@yopmail.com
```

**Modified Email:**
```text
admin@yopmaīl.com
```

**Unicode Character:** `ī` (U+012B — Latin small letter i with macron)

**Observed Result:**
- The original email address is blocked by the organization policy.
- The modified email address bypasses the restriction.
- The application displays: `Invite sent to admin@yopmaīl.com`.

**Screenshot Evidence:**
1. Screenshot showing the original `admin@yopmail.com` invitation blocked by the organization's domain restriction.
<img width="1915" height="981" alt="image" src="https://github.com/user-attachments/assets/509493ca-ee39-464e-88ec-3cbd9211adfa" />

2. Screenshot showing the successful invitation after replacing `i` with `ī`.
<img width="1914" height="967" alt="image" src="https://github.com/user-attachments/assets/5337b744-9e47-4440-b2ec-99485c3e9214" />



## Impact
An attacker with permission to invite users could bypass organization-level email domain restrictions.

- Unauthorized invitations to restricted domains.
- Circumvention of organizational access-control policies.
- Potential onboarding of users from prohibited domains.
- Increased risk of unauthorized access if invited accounts can activate and access the organization.

## Remediation
1. Apply consistent Unicode normalization and email validation before checking domain restrictions.
2. Convert internationalized domain names to their canonical ASCII representation using IDNA before comparison.
3. Enforce domain restrictions through strict server-side validation and exact domain matching.
4. Reject unsupported Unicode characters in email domains if internationalized domains are not required.
5. Use the same normalized email value for validation, invitation creation, and account activation.
