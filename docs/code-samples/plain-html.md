---
sidebar_position: 1
description: Submit a plain HTML form to a Form-Data endpoint.
---

# Plain HTML

Use a standard HTML form to send contact details to Form-Data. The browser submits the form with `POST`.

1. [Create a form endpoint](../quick-start.md#create-a-form-endpoint-in-form-data) and copy its URL from **Connect your own form**.
2. Save this example as `contact.html` and replace the `action` URL with your endpoint.
3. Open the page, submit a test message, and look for it under **Submissions** → **Inbox** in Form-Data.

```html title="contact.html"
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Contact us</title>
  </head>
  <body>
    <h1>Contact us</h1>
    <form action="https://api.form-data.com/f/YOUR_FORM_ID" method="post">
      <p>
        <label for="name">Name</label>
        <input id="name" name="name" autocomplete="name" required>
      </p>
      <p>
        <label for="email">Email</label>
        <input id="email" name="email" type="email" autocomplete="email" required>
      </p>
      <p>
        <label for="message">Message</label>
        <textarea id="message" name="message" rows="5" required></textarea>
      </p>
      <button type="submit">Send message</button>
    </form>
  </body>
</html>
```

The `name` attributes become the submission keys. If you rename any of them, update [**Settings** → **Field names**](../basic-settings.md#email-field-name) in Form-Data too.

To send visitors back to your site after a successful submission, set a [thank-you page URL](../redirect-to-thankyou.md) in Form-Data.
