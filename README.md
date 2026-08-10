# Salesforce Apex Email Service Utility

A reusable, production-ready Apex utility service for programmatic email transmission within Salesforce. This service provides structured exception handling, input validation, and optimal bulk execution configurations.

---

## Features
* **Input Protection**: Guard clauses automatically stop execution on null or missing fields to prevent runtime exceptions.
* **Partial Success Support**: Configured with `allOrNone = false` to guarantee bulk delivery even if individual recipient addresses bounce.
* **Granular Exception Logging**: Iterates through system errors to log concrete error status codes and messages instead of raw object references.

---

## Step 1: Ensure Sandbox Deliverability
Before deploying or testing your code in a Salesforce Sandbox environment, you must enable outbound email access.

1. Log into your Salesforce Org.
2. Navigate to **Setup** (Gear Icon).
3. In the *Quick Find* box, type **Deliverability** and click on it.
4. Locate the **Access Level** dropdown under the **Access to Send Email** section.
5. Change the value from *No Email* or *System Email Only* to **All Email**.
6. Click **Save**.

---

## Step 2: Create the Apex Utility Class
Deploy the utility service to your Salesforce environment using the Developer Console.

1. Open the **Developer Console** from the Setup gear menu.
2. Select **File > New > Apex Class**.
3. Name the class `EmailServiceUtility` and click **OK**.
4. Replace any default code placeholder with the following implementation:

```apex
public with sharing class EmailServiceUtility {
    
    /**
     * Sends a single plain text email to specified recipients.
     * @param toAddresses List of recipient email addresses
     * @param subject Subject line of the email
     * @param body Plain text content of the email
     */
    public static void sendMail(List<String> toAddresses, String subject, String body) {
        // Guard clause to prevent empty inputs or null pointer exceptions
        if (toAddresses == null || toAddresses.isEmpty() || String.isBlank(subject) || String.isBlank(body)) {
            System.debug(LoggingLevel.ERROR, 'EmailServiceUtility: Missing required fields.');
            return;
        }

        Messaging.SingleEmailMessage mail = new Messaging.SingleEmailMessage();
        mail.setToAddresses(toAddresses);
        mail.setSubject(subject);
        mail.setPlainTextBody(body);
        
        // Use false for the "allOrNone" parameter to prevent the whole transaction from failing if one email bounces
        Messaging.SendEmailResult[] results = Messaging.sendEmail(new Messaging.SingleEmailMessage[] { mail }, false);
        
        inspectSendResults(results);
    }
    
    private static void inspectSendResults(Messaging.SendEmailResult[] results) {
        for (Messaging.SendEmailResult res : results) {
            if (res.isSuccess()) {
                System.debug(LoggingLevel.INFO, 'Email sent successfully');
            } else {
                // Loop through specific errors to get precise log messages
                for (Messaging.SendEmailError err : res.getErrors()) {
                    System.debug(LoggingLevel.ERROR, 'Email Error: ' + err.getStatusCode() + ' - ' + err.getMessage());
                }
            }
        }
    }
}
```
5. Press `Ctrl + S` (Windows) or `Cmd + S` (Mac) to compile and save the class.

---

## Step 3: Run and Test the Script
Execute the class anonymously to verify successful delivery.

1. In the Developer Console, select **Debug > Open Execute Anonymous Window**.
2. Clear any existing lines and paste the testing script below (be sure to replace the placeholder email address with your actual testing mailbox):

```apex
List<String> recipients = new List<String>{'your-email@example.com'};
String emailSubject = 'Salesforce Apex Mailer Test';
String emailBody = 'Hello! This email was successfully triggered from Salesforce Apex code.';

// Invoke the service utility
EmailServiceUtility.sendMail(recipients, emailSubject, emailBody);
```
3. Check the **Open Log** checkbox at the bottom of the popup window.
4. Click **Execute**.

---

## Step 4: Verify Transmission Logs
Analyze execution results via the system trace logs.

1. Once the execution log window opens, find the **Filter** section at the bottom.
2. Check the **Debug Only** checkbox.
3. Confirm that the log lists the success marker statement:
   ```text
   USER_DEBUG|[LINE_NUMBER]|INFO|Email sent successfully
   ```
4. Open your destination mailbox to confirm receipt of the test message.

---

## Salesforce Governor Limits & Best Practices
* **Daily External Caps**: Salesforce production orgs are limited to sending emails to a maximum of **5,000 external email addresses** per 24-hour cycle via Apex. 
* **Target Object Mapping**: When emailing standard internal Records (**Users, Leads, or Contacts**), use `mail.setTargetObjectId(recordId)` instead of raw string email arrays. Messages utilizing target object routing **do not deduct** from your daily 5,000 external cap limit.
* **DML and Transaction Rules**: You can only invoke the `Messaging.sendEmail()` execution statement a maximum of **10 times per single transaction**. To manage bulk loads safely, construct your array architecture to pack multiple `SingleEmailMessage` elements into a comprehensive list container before running a single execution method block.
