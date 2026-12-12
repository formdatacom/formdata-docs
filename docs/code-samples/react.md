---
sidebar_position: 1
description: Submit a React contact form to Form-Data and show the result inline.
---

# React

Use this component in an existing React app to send a contact form to Form-Data and show the result on the same page.

1. [Create a form endpoint](../quick-start.md#create-a-form-endpoint-in-form-data) and copy its URL from **Connect your own form**.
2. Save the component as `ContactForm.jsx`, replace `FORM_ENDPOINT` with your endpoint URL, and render `<ContactForm />` on your contact page.
3. Submit a test message and look for it under **Submissions** → **Inbox** in Form-Data.

```jsx title="ContactForm.jsx"
import { useState } from 'react';

const FORM_ENDPOINT = 'https://api.form-data.com/f/YOUR_FORM_ID';

export default function ContactForm() {
  const [status, setStatus] = useState('idle');

  async function handleSubmit(event) {
    event.preventDefault();
    if (status === 'sending') return;

    const form = event.currentTarget;
    const fields = Object.fromEntries(new FormData(form));
    setStatus('sending');

    try {
      const response = await fetch(form.action, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(fields),
      });

      if (!response.ok || (await response.json()).success !== true) {
        throw new Error('Form submission failed');
      }

      form.reset();
      setStatus('success');
    } catch {
      setStatus('error');
    }
  }

  return (
    <form action={FORM_ENDPOINT} method="post" onSubmit={handleSubmit}>
      <p>
        <label>Name <input name="name" autoComplete="name" required /></label>
      </p>
      <p>
        <label>Email <input name="email" type="email" autoComplete="email" required /></label>
      </p>
      <p>
        <label>Message <textarea name="message" rows={5} required /></label>
      </p>
      <button type="submit" disabled={status === 'sending'}>
        {status === 'sending' ? 'Sending…' : 'Send message'}
      </button>
      <p role="status">
        {status === 'success' && 'Thanks! Your message was sent.'}
        {status === 'error' && 'Your message could not be sent. Please try again.'}
      </p>
    </form>
  );
}
```

Leave the form's **Redirect URL** empty so the component gets a JSON response. If you prefer a [thank-you page](../redirect-to-thankyou.md), use a native form POST by removing `onSubmit` and the submission handler.
