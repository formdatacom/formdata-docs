---
sidebar_position: 1
description: Using Form-Data on a Webflow site
---

# Webflow

Webflow is a great platform for building websites. One of its nice features is that you can export your site's html, so you can host it anywhere without paying for Webflow hosting.

But once you export your Webflow site, how can you handle form submissions?

[Form-Data.com](https://form-data.com) provides a secure service that accepts your form submissions, filters spam, notify you by email, sends a templated email to your client, and integrates with any CRM or other tool that you are using through Zapier.

In order to process your submissions through form-data follow these steps:

### 1. Login to Form-Data

Go to [https://app2.form-data.com](https://app2.form-data.com) and login or signup

### 2. Create a form in your workspace

Open **Forms** and click **New form**.

![Forms toolbar with the New form button](/img/getting-started/new-form.png)

### 3. Name your form

Enter a name and click **Create form**.

![New form dialog with Contact form entered as the name](/img/getting-started/form-name.png)

### 4. Set email notifications

1. Open **Notifications** and turn on **Send notifications**.
2. In **Send notifications to**, enter one or more addresses separated by commas or new lines.
3. Click **Save**.

![Email notifications enabled with a sample recipient](/img/email/email-notification.png)

### 5. Copy your endpoint URL

Open **Connect your own form** and click the copy icon next to the endpoint URL.

![Connect your own form shows the endpoint and copy button](/img/getting-started/copy-url.png)

### 6. Configure Webflow

1. Select your form in Webflow and open its **Settings** panel.
2. Under **Send to**, remove **Webflow** and **Email notifications** if they are listed. Add **Custom action**.
3. Paste the Form-Data endpoint in the action field, select **POST**, and save.
4. Publish your site, or export the updated code if you host it elsewhere.

[See Webflow’s custom action instructions](https://help.webflow.com/hc/en-us/articles/33961347548563-How-do-I-add-forms-in-Webflow#send-submissions-using-a-custom-action).

### 7. Sit back and relax

You're good to go! Submissions made to your Webflow site will now be sent to your email, and also appear in your Form-Data Inbox.

Take the time to explore all other options in Form-Data.
