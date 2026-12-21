---
sidebar_position: 3
---

# Basic settings

Under the _Settings_ menu of your form you will find some basic settings. Let's go through them:

### Form name

The _Form name_ lets you give a custom name to a form handler. This name is only visible to you and helps you remember what the form is for. You can change the name anytime without affecting anything.

### Form availability

Go to **Settings → Form availability → Edit schedule**. Turn on **Opens on**, **Closes on**, or both. Choose the date, time and time zone, then select **Save schedule**. Use **Message after closing** to tell visitors what to do next, such as where to join a waiting list. The message can contain up to 300 characters and appears both when the deadline passes and when the form fills up.

For example, if registration opens at 09:00 and closes at 17:00, visitors can submit at 09:00. A submission arriving at 17:00 is too late, even if the visitor opened the form earlier.

You can publish and share the link in advance. Hosted and embedded forms show the opening time and switch to the form automatically. **Open now** keeps the scheduled closing time. **Close now** stops new submissions. **Reopen** lets visitors submit again. Changes apply without republishing, though the public page may briefly show the previous schedule.

#### Submission limit

Turn on **Submission limit** in **Edit schedule** and enter a positive whole number. You can use the limit alone or with either date. With a limit of 50 and a Friday deadline, the form closes at the 50th submission or the deadline, whichever comes first.

Counting starts when you save. Earlier submissions stay outside the count. Submissions being checked for spam temporarily take a place. If a submission is flagged as spam, its place becomes available again while the schedule allows.

Select **Refresh** to see the current count. Raising the limit keeps your progress. **Start a new count** starts at zero without deleting any responses. Removing a limit ends the count. Adding it again starts a fresh count. Deleting responses from the inbox has no effect on the count.

The limit counts submissions. For a workshop with 20 seats, ask each attendee to register separately and set **Maximum submissions** to **20**. A single response listing three attendees still counts as one submission.

If the form is full, raise the limit or start a new count to accept more responses. If the deadline has also passed, extend or remove it. Setting a limit does not reserve account credits.

Scheduling controls submission access. The published form definition remains public. If you supply your own HTML, your site controls when to display the fields. See [handling unavailable forms with AJAX](./using-ajax.md#handling-unavailable-forms).

### Email field name

For your own HTML form, open **Settings** → **Field names** in the form editor. Fill in **Email field**, **User’s name field**, and **Message field** where applicable, then click **Save**. Form Studio fills in these settings automatically.

![Field names settings for an HTML form](/img/field-names.png)

This setting is used by both the [spam filter](./spam-filter/auto-filtering) and the [auto-respond](./email/auto-response) feature, and therefore it is important to make sure that it's set correctly.

You need to provide the `name` of the input field in your HTML form that is used to collect the users' email address.

For example, in the following form, the field name is `email`:
```html
<form id="contact" action="https://api.form-data.com/f/xxx" method="post">
  <input placeholder="Your name" type="text" name="name" required >
  <input placeholder="Your Email Address" type="email" name="email" required>
  <textarea placeholder="Type your Message Here...." name="message" required></textarea>
  <button name="submit" type="submit">Submit</button>
</form>
```


