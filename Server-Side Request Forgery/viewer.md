## Title
SSRF via Webhook Test Endpoint Allows Local File Read

## Description

**Affected URL:** https://viewer.pwnedbox.site/

The webhook testing functionality accepts a user-controlled endpoint URL and makes a server-side request to verify the endpoint. The application does not properly restrict URL schemes.

By supplying `file:///etc/passwd` as the webhook URL, the server processes the local file and returns its contents in the response. This allows an attacker to read sensitive files from the server's filesystem.

## Steps to Reproduce

1. Open the application and navigate to **Webhooks**.
2. Enter a Burp Collaborator URL in the Webhook Endpoint URL field.
3. Select an event type and click **Send Test Event**.
4. Observe the incoming DNS and HTTP interactions in Burp Collaborator, confirming server-side interaction.
5. Capture the test event request using Burp Suite and send it to Repeater.
6. Modify the `webhook_url` parameter:

   ```text
   webhook_url=file:///etc/passwd
   ```

7. Send the modified request.
8. Observe that the response contains the contents of the server's `/etc/passwd` file.

## POC (Proof of Concept)

**Screenshot 1:** Webhook configuration page showing the user-controlled endpoint URL and Send Test Event functionality.
<img width="1919" height="978" alt="image" src="https://github.com/user-attachments/assets/2ce8ced2-05f8-4223-8fb9-180b3223b970" />


**Screenshot 2:** Burp Collaborator showing incoming DNS and HTTP interactions from the server.
<img width="1915" height="1011" alt="image" src="https://github.com/user-attachments/assets/94e96bf8-dd30-43b9-b170-4f4fc62bdc79" />


**Screenshot 3:** External callback verification showing the observed source IP.
<img width="1058" height="570" alt="image" src="https://github.com/user-attachments/assets/a4e08d7c-6fc9-4c45-9f90-273ac720f132" />


**Screenshot 4:** Burp Repeater request using `file:///etc/passwd`, with the server's `/etc/passwd` contents visible in the response.
<img width="1919" height="929" alt="image" src="https://github.com/user-attachments/assets/d3f0dd04-3d85-4780-a0d4-8fa7df6346ac" />


## Impact

An attacker may exploit this functionality to read local files accessible to the application process. Depending on file permissions and application configuration, this could expose sensitive system information, configuration files, or other confidential data.

## Remediation

- Allow only trusted URL schemes, such as `https://` and `http://`.
- Block local file schemes, including `file://`.
- Validate and restrict user-supplied webhook destinations.
- Prevent requests to localhost, private IP ranges and internal network services.
- Run the application with minimum filesystem permissions.
- Avoid returning internal file contents or detailed server-side errors in responses.
