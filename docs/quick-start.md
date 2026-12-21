---
sidebar_position: 2
---

# Quick start

Connect your first form, collect submissions, and get email notifications - in just a few minutes

Using WordPress? Follow the [WordPress guide](./integrations/wordpress.md) to embed a Studio form or connect Contact Form 7.

<iframe width="560" height="315" src="https://www.youtube-nocookie.com/embed/Y5VuoHQQASk" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

## Before you begin

Here is what you will need:
* A **Form-Data** account. You can sign up [here](https://app2.form-data.com).
* An **HTML form**. If you just want to test things up, you can use this [codepen form](https://codepen.io/danbars/pen/PodbWLr). 

## Create a form endpoint in Form-Data

After you have signed up and logged in to [Form-Data](https://app2.form-data.com), follow these steps:

### 1. Create a form in your workspace
Open **Forms** in your workspace and click **New form**.

![Forms toolbar with the New form button](/img/getting-started/new-form.png)

### 2. Name your form endpoint

Enter a name and click **Create form**.

![New form dialog with Contact form entered as the name](/img/getting-started/form-name.png)

### 3. Turn on email notifications

1. Open **Notifications** and turn on **Send notifications**.
2. In **Send notifications to**, enter one or more email addresses separated by commas or new lines.
3. Click **Save**.

![Email notification settings with a sample recipient](/img/email/email-notification.png)

### 4. Copy the form-handler URL

Open **Connect your own form** and click the copy icon next to the endpoint URL.

![Connect your own form shows the endpoint and copy button](/img/getting-started/copy-url.png)

## Build your HTML form

* You can use plain HTML, or any frontend framework that you like, such as Vue, React, Svelte, etc. You can also use full-blown site builders such as Webflow.
* If you just want to test things up, you can use this [codepen form](https://codepen.io/danbars/pen/PodbWLr).
* Or, you can just use the test form that is available inside Form-Data under **Connect your own form**. Use **Playground** to try a request or **Code samples** to try an HTML form.

Regardless of the stack that you choose, a form will essentially look like this:
```html
<form id="contact" action="YOUR_FORM_HANDLER_URL" method="post">
  <input placeholder="Your name" type="text" name="name" required >
  <input placeholder="Your Email Address" type="email" name="email" required>
  <textarea placeholder="Type your Message Here...." name="message" required></textarea>
  <button name="submit" type="submit">Submit</button>
</form>
```
There are 2 important thing to note here:
* The form's `action` attribute. Paste your form's handler URL into the `action` attribute, replacing the string `YOUR_FORM_HANDLER_URL`. 
* Each field has a `name` attribute. This is the name of the field that you'll get inside Form-Data when the form is submitted.


## Set a deadline or submission limit (optional)

By default, your form accepts submissions at any time. To run a registration or application period, [set the form’s availability](./basic-settings.md#form-availability) before sharing the link. If you want to exclude test entries, enable the submission limit after testing.

## Ta-Da!

That's it! You now have a fully functional form that can collect submissions and send you email notifications. 

Read the rest of the documentation to find out about all the other features.
