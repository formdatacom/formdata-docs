---
sidebar_position: 5
---

# Using AJAX

There are 2 ways in which you can submit a form:
* As a `POST` request that changes the browser's address
* As an AJAX request (`fetch` or `XHR`) that happens asynchronously

The second method, since you control when the request is being sent and how to handle the response, you can create a more customized user experience.

AJAX requests are sent using the browser's `fetch` API, or the older `XHR` API. There are also some libraries that create a wrapper around these APIs, such as JQuery and Axios. 

Form-Data accepts AJAX requests, as long as the `Content-Type` header is set to `application/json`, and the body is indeed a valid JSON. 
A successful submission without a redirect returns the following JSON object.
```json
{ "success": true }
```

Refer to the code samples section to see how to use it


## Handling unavailable forms

A form with [availability rules](./basic-settings.md#form-availability) responds with HTTP 409 outside its submission window or once it reaches its submission limit. Before opening, the error code is `FORM_NOT_OPEN_YET` and `error.data.opensAt` contains the UTC opening time. A closed form returns `FORM_CLOSED`. For a time cutoff, `error.data.reason` is `deadline` and `error.data.closesAt` contains the cutoff. At the submission limit, the reason is `limit`. A 409 means the submission was declined.

If the counter is unavailable, the endpoint returns HTTP 503 with `FORM_UNAVAILABLE`. Preserve answers and offer a retry. For a capped form, send a unique `Idempotency-Key` header per submission and reuse it when retrying that submission.

Keep the visitor's answers in place and display the message as plain text. For example, after a JSON POST with `fetch`, handle the response before showing success.

```js
if (response.status === 409) {
  const { error } = await response.json()
  if (['FORM_NOT_OPEN_YET', 'FORM_CLOSED'].includes(error.code)) {
    document.querySelector('[role="alert"]').textContent = error.message
  }
}
```
