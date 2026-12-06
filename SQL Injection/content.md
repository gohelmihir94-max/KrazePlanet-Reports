## Title
ORDER BY SQL Injection - Grab

## Description
**Affected URL:** https://content.pwnedbox.site/index.php

An SQL Injection vulnerability was identified in the Grab Drive WordPress application, within the Formidable Forms preview functionality. The `order_by` parameter inside the `after_html` shortcode appears to be processed without proper validation, potentially allowing user-controlled input to influence database query ordering. The application returns dynamically generated form data in the HTTP response.

## Steps to Reproduce
1. Open https://content.pwnedbox.site/ and navigate to the WordPress Admin Dashboard.
2. Navigate to **Forms** and open the Driver Partner Registration form.
3. Intercept the AJAX preview request to `/index.php` using Burp Suite.
4. Send the request to Repeater and identify the `after_html` parameter containing the `display-frm-data` shortcode.
5. Test the `order_by` parameter with SQL injection payloads and observe differences in the server response.

## POC (Proof of Concept)

**Affected Parameter:** `after_html` (shortcode attribute: `order_by`)

**Observed Request:**
```http
POST /index.php HTTP/1.1
Host: content.pwnedbox.site
Content-Type: application/x-www-form-urlencoded

action=frm_forms_preview&after_html=XXX[display-frm-data id=1 order_by=id limit=3 order=id]YYY
```

**Observed Evidence:**
- The application processes the `display-frm-data` shortcode through the preview request.
- Changing the shortcode's form ID produces a corresponding server response.
- The HTTP response contains dynamically generated form fields and database records.

## Screenshot Evidence

1. **Screenshot 1:** Intercepted Formidable Forms preview request showing the `after_html` parameter and shortcode attributes.
 <img width="1913" height="973" alt="image" src="https://github.com/user-attachments/assets/a2f6ba72-ce33-43dc-9518-12355cbe6e39" />

2. **Screenshot 2:** Modified preview request showing the form ID parameter in Burp Suite.
 <img width="1919" height="1024" alt="image" src="https://github.com/user-attachments/assets/725e1087-7bf8-4003-90f0-7a455d203cd6" />
  
3. **Screenshot 3:** Server response displaying the rendered form fields and database records.
 <img width="1918" height="1005" alt="image" src="https://github.com/user-attachments/assets/6c9a510a-d370-40ce-b09f-15ce73c9dfa0" />


## Impact
- It allows attackers to perform unauthorized database queries.
- It potentially leads to sensitive database information disclosure.
- It allows attackers to manipulate database query results through crafted input.

## Remediation
- Filter and validate user-controlled input, particularly SQL-related parameters such as `order_by`.
- Use parameterized queries and prepared statements wherever applicable.
- Implement strict allowlisting for permitted database column names and sorting directions.
- Avoid directly incorporating user-controlled shortcode attributes into SQL queries.
