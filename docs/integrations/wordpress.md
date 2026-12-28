---
sidebar_position: 3
description: Embed a published Studio form or forward Contact Form 7 submissions from WordPress.
---

# WordPress

Use the **Form-Data** plugin to embed a published Studio form on a WordPress page or forward submissions from an existing Contact Form 7 form to your Form-Data inbox.

## Install the plugin

Sign in to WordPress as an administrator. Open **Plugins → Add New Plugin**, search for **Form-Data – Form Backend & Spam Protection**, then select **Install Now** and **Activate**. You can also find it in the [WordPress plugin directory](https://wordpress.org/plugins/form-data/).

## Embed a published Studio form

You can embed a public Studio form by URL or ID as soon as the plugin is active. Connecting a workspace lets administrators pick a published form from that workspace.

1. Publish your form in Studio and copy its public form URL. [Open Form-Data Studio](https://studio.form-data.com/)
2. Edit the WordPress page or post and add the **Form-Data Form** block.
3. Paste the public URL or form ID. If your site is connected to the workspace, you can use **Load published forms** to select the form.
4. Enter a descriptive **Form title** and adjust **Height in pixels** to fit the form.
5. Select **Check availability**, then open **Preview form**. Preview the WordPress page on desktop and mobile before publishing it.

### Use a shortcode

In the Classic Editor or a **Shortcode** block, paste this example and replace `FORM_ID` with your published Studio form ID.

```text
[form_data id="FORM_ID" title="Contact us" height="720"]
```

You can also use `url` in place of `id` and pass the published Studio URL. If the embed is unavailable, confirm the form is still published in Studio and that the block or shortcode points to it.

## Connect Contact Form 7

Activate [Contact Form 7](https://wordpress.org/plugins/contact-form-7/), create or select a WordPress form, and create a destination in the Form-Data workspace that should receive its submissions. [Create a Form-Data form endpoint](../quick-start.md#create-a-form-endpoint-in-form-data)

### Connect your workspace

1. In the WordPress admin sidebar open **Form-Data**, then select **Connect to Form-Data**.
2. Select **Review connection in Form-Data** and sign in as the owner of the workspace you want to use.
3. Check the WordPress site address and select your workspace. If prompted, review the Terms of Use and confirm that you’re authorized to connect the site. Select **Approve connection**.
4. Return to WordPress and select **Finish connection**. Select **Test connection and refresh status** to verify access to the workspace.

### Set up and test forwarding

1. In **Form-Data**, find the **Contact Form 7** section and select **Refresh Form-Data destinations**.
2. Expand the WordPress form by name, choose a **Form-Data destination**, and select the **Fields to forward**. Choose only the fields the destination needs.
3. Select **Save mapping**, then **Test saved destination** to verify access without sending a submission.
4. Send a test from the WordPress page containing the form. Check the Contact Form 7 email, the **Inbox** for the destination in Form-Data, and any [email notifications](../email/email-notifications.md) enabled on the destination. The WordPress **Form-Data** screen shows the latest forwarding result for the form.

The default **Additional destination** mode keeps Contact Form 7’s configured WordPress email active. If both systems send notifications to the same address, the recipient may receive two emails.

### Troubleshoot forwarding

- **The destination is missing.** Confirm you connected the intended workspace and refresh destinations. The plugin only lists destinations that can accept forwarded submissions. Contact Form 7 forms with file uploads or storage disabled are ineligible for forwarding.
- **The connection expired or was revoked.** Start a new connection in WordPress and have the workspace owner approve it. Approval requests expire after 15 minutes.
- **The test email arrived but the inbox is empty.** Check the forwarding result and credit status under **Form-Data** in WordPress. If the workspace runs out of credits, Form-Data holds eligible submissions for up to 30 days, emails the workspace owner, and resumes processing automatically when enough credits are added before expiry.
- **You need to stop forwarding one form.** Expand the form under **Contact Form 7** and select **Remove mapping**.

## Privacy and disconnecting

Visitors’ browsers load Studio embeds from Form-Data and send submissions directly to the service. With Contact Form 7 forwarding, WordPress sends the selected fields and can include the browser user agent and referrer. Visitor IP forwarding is off by default. When spam filtering applies, Form-Data may send submission details to CleanTalk. If you enable No-Bounce Email Protection for the destination form, Form-Data can also send the submitted email address to Reoon to check deliverability. Review what your site sends when updating its privacy notice. [Form-Data Visitor Privacy Notice](/legal/privacy-notice)

To stop forwarding from the site, select **Disconnect** on the WordPress **Form-Data** screen. The workspace owner can also revoke access using **Manage WordPress connections** in Form-Data. Public embeds continue to work after disconnecting while the plugin stays active and the Studio forms remain published. Deleting the plugin removes its local settings. Previously received submissions remain in Form-Data according to the destination’s retention settings.
