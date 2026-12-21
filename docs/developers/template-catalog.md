---
sidebar_position: 7
title: Form template catalog
---

# Find a starter form

Use the catalog when you want a hosted form or an example of one technique. In Forms Town, select a starter, try its preview and choose **Use in Studio**. Catalog previews do not send answers. File controls in the gallery become notices until you open the draft in Studio. Uploads require an active, configured form.

This page describes catalog `v1-fbd7ea776d26`. Check that your MCP server lists `searchFormTemplates` or that your CLI includes `fd templates` before using these examples.

## With an agent

1. Call `searchFormTemplates` with `{"query":"quote request"}` for metadata. For conditional examples use `{"category":"technical","features":["conditional visibility"]}`. Every requested feature must match. Use the same filters and pass the returned `nextCursor` as `cursor` to get another page.
2. Call `getFormTemplate` with `{"id":"quote-request-form","version":"v1-fbd7ea776d26"}`. Use the version from your search. An unavailable version returns an error.
3. Edit the returned descriptor locally. Request individual topics with `getFormDescriptorGuide`. Check the result with `validateFormDescriptor` and save the file. To preview a public draft pass only the descriptor to `createFormStudioLink`. Anyone with that link can read the form source. Leave out private information and credentials.
4. Review the exact draft and destination with the owner before publishing from Studio or a signed-in CLI. Previewing a template does not configure delivery.

## With the CLI

Search and retrieval use the offline snapshot bundled with your CLI. The preview opens Studio in the browser. To retain changes create a copy in an initialized project.

```sh
fd templates search "quote request" --json
fd templates search --category technical --features logic --json
fd templates get contact --catalog-version v1-fbd7ea776d26 --json
fd preview --template contact
fd form create --template contact --name inquiry
```

## Available templates

| ID | Category | Purpose |
|---|---|---|
| `appointment-request` | business | Request a service, date and preferred time without reserving a slot. |
| `contact` | business | Collect a name, email address and message. |
| `customer-feedback` | business | Ask for more detail when a customer gives a low rating. |
| `dynamic-pricing-calculator` | business | Estimate a service fee from hours, priority and extras. |
| `event-registration` | business | Collect session preferences and dietary needs. |
| `example-calculated-total` | technical | Calculate a total from the quantity at $12 per item. |
| `example-conditional-fields` | technical | Require a company name only for business inquiries. |
| `example-dynamic-label` | technical | Personalize a question with a name or a neutral fallback. |
| `example-multi-step` | technical | Validate the first step and keep answers when going back. |
| `example-validation` | technical | Check a short answer against both length boundaries. |
| `internship-application-form` | business | Ask about studies, availability and a résumé. |
| `job-application-form` | business | Ask about experience, availability and a résumé. |
| `multi-step-survey` | business | Multi-step customer survey with personal info, preferences, and feedback sections |
| `newsletter-signup` | business | Ask for consent to receive email updates. |
| `project-brief-submission` | business | Estimate effort from project scope and budget type. |
| `quote-request-form` | business | Estimate a price range from services and budget. |
| `registration` | business | User registration form with name, email, and terms acceptance |
| `sales-lead-qualification-form` | business | Qualify a lead by interest, urgency and budget. |
| `support-request` | business | Route requests by category and urgency. Ask for an order reference for billing. |
| `survey` | business | Feedback survey with satisfaction rating, usage frequency, and suggestions |
| `volunteer-signup-form` | business | Collect preferred tasks and alternate availability. |
