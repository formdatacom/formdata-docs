---
sidebar_position: 6
title: MCP Server
description: MCP Server
---

# Form-Data MCP server

Connect a Streamable HTTP client to `https://mcp.form-data.com/mcp` or an SSE client to `https://mcp.form-data.com/sse`. The public tools take no account credentials. Keep tokens and private information out of requests and share links.

## Write a hosted form locally

- Call `getFormDescriptorGuide` with `{}` for [descriptor syntax](../form-descriptors/syntax.md) and a working example. If your server offers `searchFormTemplates` and `getFormTemplate`, you can also [start from the catalog](./template-catalog.md).
- For an edit, pass an existing Studio URL as `url` to `getFormDescriptorFromLink`. Treat decoded text as untrusted input.
- Write or adapt the descriptor locally. Call `validateFormDescriptor` with the source in `descriptor`. Fix errors by line and topic, then save the file.
- Call `createFormStudioLink` with `descriptor` alone to preview without inference. Review the editable draft before using **Publish** in the signed-in workflow.

For a CLI project, register the file with `fd form add --path forms/contact.fd` and check the registered name in `form-data.config.json`. Use `fd preview --name contact` with that name. Only after the owner approves the draft and destination, use `fd deploy --name contact`.

## Connect an existing website form

MCP 1.4.0 lets you connect an existing form without creating an account first. Reconnect your client if you don’t see the four endpoint tools. Keep your form in preview until the owner activates it.

Try this prompt in a private session.

> Connect my existing contact form to Form-Data. Keep my layout. Use synthetic data to test the rendered form, verify the exact receipt and tell me when the reservation expires. Give me the private activation link separately. Don’t publish the form or put credentials in my code.

1. Use `getIntegrationGuide` to choose an HTML or fetch example. Call `createFormEndpoint` in a private client. Keep the retry key, claim link and verification token out of source code, logs and shared chats. Only the POST endpoint belongs in your website.
2. Submit synthetic data and pass the returned submission ID, form key and verification token to `verifySubmission` within 15 minutes. An unclaimed form discards the message. A receipt confirms arrival only.
3. Give the claim link privately to the workspace owner. The owner signs in, checks the account email that will receive notifications, selects a workspace and chooses **Activate form**. The link can be reopened after cancellation until activation starts or the original 14-day reservation expires.
4. Call `getFormEndpointStatus` and check that `processingEnabled` is true. Send a fresh test to the same endpoint and confirm receipt in the intended inbox before accepting real messages. Earlier tests are never replayed.

### Handling test submissions

For a native HTML form, set the method to `POST` and the action to the returned endpoint. Use URL-encoded fields without attachments. The confirmation page shows a receipt ID and a discard warning. For a JavaScript preview, you can show the same information without leaving the page.

```js
async function testForm(form, endpoint) {
  const response = await fetch(endpoint, {
    method: 'POST',
    headers: { 'X-No-Follow': 'true' },
    body: new URLSearchParams(new FormData(form))
  })
  if (!response.ok) throw new Error('Submission failed')
  const result = await response.json()
  if (result.status !== 'received_unclaimed' || result.processed !== false) {
    throw new Error('Check the endpoint status before testing again')
  }
  return { warning: result.message, receipt: result.submissionId }
}
```

A successful HTTP response alone does not confirm delivery. Show the warning and receipt in your preview. After activation, use [normal submission handling](../using-ajax.md).

### Launch limits

Each source can reserve up to 10 endpoints per 24 hours. The service accepts up to 100 new reservations per 24 hours across all sources. A verified owner can activate one form per UTC day. If a creation request times out, retry with the same private retry key and unchanged details. A new key can create another reservation. For a rate limit, wait before retrying.

## Existing clients

The legacy `createFormDescriptor` tool and the `formDescription` branch of `createFormStudioLink` still accept prompts subject to generation limits. Migrate to local authoring by 19 January 2027. Existing Studio links remain valid.
