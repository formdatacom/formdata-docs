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

Endpoint reservations are in a private pilot. Public MCP clients cannot create an endpoint yet. The following steps apply only when your server lists all four endpoint tools.

1. Use `getIntegrationGuide` to choose an HTML or fetch example. Call `createFormEndpoint` in a private client. Keep the retry key, claim link and verification token out of source code, logs and shared chats. Only the POST endpoint belongs in your website.
2. Submit synthetic data and pass the returned submission ID, form key and verification token to `verifySubmission` within 15 minutes. An unclaimed form discards the message. A receipt confirms arrival only.
3. Give the claim link privately to the workspace owner. The owner signs in, checks the account email that will receive notifications, selects a workspace and chooses **Activate form**. The link can be reopened after cancellation until activation starts or the original 14-day reservation expires.
4. Call `getFormEndpointStatus` and check that `processingEnabled` is true. Send a fresh test to the same endpoint and confirm receipt in the intended inbox before accepting real messages. Earlier tests are never replayed.

## Existing clients

The legacy `createFormDescriptor` tool and the `formDescription` branch of `createFormStudioLink` still accept prompts subject to generation limits. Migrate to local authoring by 19 January 2027. Existing Studio links remain valid.
