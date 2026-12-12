---
sidebar_position: 1
description: Submit a Vue contact form to Form-Data and show the result inline.
---

# Vue

Use this single-file component in an existing Vue 3 app to send a contact form to Form-Data and show the result on the same page.

1. [Create a form endpoint](../quick-start.md#create-a-form-endpoint-in-form-data) and copy its URL from **Connect your own form**.
2. Save the component as `ContactForm.vue`, replace `FORM_ENDPOINT` with your endpoint URL, and import and render `ContactForm` on your contact page.
3. Submit a test message and look for it under **Submissions** → **Inbox** in Form-Data.

```vue title="ContactForm.vue"
<script setup>
import { ref } from 'vue';

const FORM_ENDPOINT = 'https://api.form-data.com/f/YOUR_FORM_ID';
const status = ref('idle');

async function handleSubmit(event) {
  if (status.value === 'sending') return;

  const form = event.currentTarget;
  const fields = Object.fromEntries(new FormData(form));
  status.value = 'sending';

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
    status.value = 'success';
  } catch {
    status.value = 'error';
  }
}
</script>

<template>
  <form :action="FORM_ENDPOINT" method="post" @submit.prevent="handleSubmit">
    <p>
      <label>Name <input name="name" autocomplete="name" required></label>
    </p>
    <p>
      <label>Email <input name="email" type="email" autocomplete="email" required></label>
    </p>
    <p>
      <label>Message <textarea name="message" rows="5" required></textarea></label>
    </p>
    <button type="submit" :disabled="status === 'sending'">
      {{ status === 'sending' ? 'Sending…' : 'Send message' }}
    </button>
    <p role="status">
      <template v-if="status === 'success'">Thanks! Your message was sent.</template>
      <template v-else-if="status === 'error'">Your message could not be sent. Please try again.</template>
    </p>
  </form>
</template>
```

Leave the form's **Redirect URL** empty so the component gets a JSON response. If you prefer a [thank-you page](../redirect-to-thankyou.md), use a native form POST by removing `@submit.prevent` and the submission handler.
