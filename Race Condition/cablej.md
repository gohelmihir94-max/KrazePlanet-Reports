## Title
Urban Dictionary - Race Condition in Definition Votes

## Description
**Affected URL:** https://cablej.pwnedbox.site/

The definition voting functionality is vulnerable to a race condition. By sending multiple concurrent requests to the `/vote.php` endpoint for the same definition, the application processes repeated upvote operations instead of enforcing the intended one-vote restriction.

As a result, a single authenticated user can increase the vote count multiple times through concurrent requests.

## Steps to Reproduce
1. Log in to https://cablej.pwnedbox.site/ and open a definition.
2. Click the Like (upvote) button and intercept the request using Burp Suite.
3. Send the `POST /vote.php` request to Burp Repeater.
4. Create multiple identical requests and send them concurrently using a parallel request group.
5. Refresh the definition and compare the vote count.

## POC (Proof of Concept)
**Lab Address:** https://cablej.pwnedbox.site/

**HTTP Method:** POST

**Affected Endpoint:** `/vote.php`

**Affected Parameters:**
- `defid`: `1`
- `direction`: `up`

**Request:**
```http
POST /vote.php HTTP/2
Host: cablej.pwnedbox.site
Cookie: PHPSESSID=<valid-session>
Content-Type: multipart/form-data; boundary=<boundary>

--<boundary>
Content-Disposition: form-data; name="defid"

1
--<boundary>
Content-Disposition: form-data; name="direction"

up
--<boundary>--
```

**Testing Method:**

Multiple identical upvote requests were configured in Burp Suite Repeater and submitted concurrently using the parallel request group.

**Observed Result:**
- Initial upvote count: `1853`
- Vote count after concurrent requests: `1867`
- Observed increase: `14` votes
- Server response showed `success: true`, `user_vote: "up"`, and an updated upvote count.

The result indicates that concurrent requests can cause multiple vote increments for the same definition.

**Screenshot Evidence:**
1. Initial definition page showing 1853 upvotes and the intercepted `POST /vote.php` request.
<img width="1919" height="1017" alt="image" src="https://github.com/user-attachments/assets/4390bfd3-3d2d-4681-9c9a-93dddf136dba" />

2. Burp Repeater showing parallel requests and the successful response with updated vote count.
<img width="1919" height="975" alt="image" src="https://github.com/user-attachments/assets/29a880b5-1269-4d4d-9faa-c507b26de54a" />

3. Definition page showing the updated count of 1867 upvotes.
<img width="961" height="1012" alt="image" src="https://github.com/user-attachments/assets/4ea3f6e5-2f6e-46f7-815c-ff837b7fae43" />


## Impact
An attacker may exploit this vulnerability to manipulate definition voting statistics.

- Increase upvote or downvote counts through concurrent requests.
- Artificially manipulate definition popularity.
- Distort community voting results and ranking.
- Reduce the reliability of vote-based content visibility and recommendations.

## Remediation
1. Enforce one vote per user per definition using a unique database constraint.
2. Perform vote validation and database updates atomically.
3. Prevent concurrent requests from bypassing existing vote restrictions.
4. Use database transactions and appropriate row-level locking.
5. Ensure repeated requests from the same user are handled idempotently.
