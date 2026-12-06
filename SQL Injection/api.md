## Title
Boolean-based Blind SQLi - inDrive

## Description
**Affected URL:** https://api.pwnedbox.site/index.php?api/ten-drives/custom-winners/ten_drive_kz_second_weeks/number_trips/1/5/phone

A Boolean-based Blind SQL Injection vulnerability was identified in the inDrive campaign API. The application appears to process user-controlled input in the API endpoint without properly handling SQL queries. A SQL injection payload was accepted, and the request completed with an observable response-time difference, indicating potential SQL injection.

## Steps to Reproduce
1. Open https://api.pwnedbox.site/ and navigate to the inDrive campaign page.
2. Intercept the API request using Burp Suite when the winner information is generated.
3. Send the request to Burp Suite Repeater.
4. Modify the `number_trips` parameter by injecting the SQL payload: `(select%3...` (as shown in the POC screenshot).
5. Send the modified request and observe the response and execution time.

## POC (Proof of Concept)
**Observed Evidence:**
- The original API request returned the campaign winner information.
- The modified request containing the SQL injection payload returned HTTP 200 OK.
- Burp Suite Repeater displayed an execution time of approximately 10,616 milliseconds.

## Screenshot Evidence

1. **Screenshot 1:** Original inDrive API request and campaign winner page.
   <img width="1919" height="1024" alt="image" src="https://github.com/user-attachments/assets/dbb87d2d-be50-4e80-8e3c-14b8830e4199" />


2. **Screenshot 2:** Modified SQL injection request and Burp Suite response-time evidence.
    <img width="1917" height="991" alt="image" src="https://github.com/user-attachments/assets/165ce882-68f5-4ef9-bbd2-1247778740e2" />


## Impact
- It allows attackers to perform unauthorized database queries.
- It potentially leads to sensitive database information disclosure.
- It allows attackers to extract database information through SQL injection techniques.

## Remediation
- Filter out SQL injection characters and malicious SQL expressions before processing user input.
- Use parameterized queries and prepared statements instead of dynamically constructed SQL queries.
- Validate all user-controlled input on the server side.
- Apply least-privilege permissions to the database account.
