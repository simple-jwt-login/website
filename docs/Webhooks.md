---
slug: /webhooks/
title: WordPress Login and User Webhooks
sidebar_label: Webhooks
description: Fire HTTP notifications to external endpoints on login, register, and other Simple JWT Login events with a custom JSON payload.
keywords: [WordPress webhook, JWT webhook, WordPress REST API webhook, Simple JWT Login webhook, HTTP notification WordPress, event-driven WordPress]
author: Nicu Micle
author_url: https://github.com/nicumicle
---

Webhooks let you push notifications to any external HTTP endpoint when plugin events occur - no polling required. Use them to sync user activity to a CRM, trigger CI pipelines, send Slack alerts, or integrate with any service that accepts HTTP calls.

Webhooks are **disabled by default**. Enable them in **Settings → Simple JWT Login → Webhooks → Config**.

---

## Configuration

![Webhooks configuration](/assets/images/screenshots/config/webhooks.png)

### Enable Webhooks

Toggle the **Enable Webhooks** switch at the top of the Webhooks page to activate the feature. Each individual webhook also has its own enable/disable toggle, so you can disable specific hooks without deleting them.

---

### Adding a Webhook

Click **Add Webhook** to create a new entry. Each webhook is configured with the following fields:

#### Endpoint URL

The full URL that receives the HTTP request when the event fires.

```
https://example.com/webhook
```

#### HTTP Method

The HTTP verb to use when calling the endpoint. Supported methods: `GET`, `POST`, `PUT`, `PATCH`, `DELETE`.

Default: `POST`

#### Trigger Events

Select one or more events that fire this webhook. Each event corresponds to a specific plugin action:

| Event | Trigger |
| :---- | :------ |
| `login` | User successfully auto-logged in via JWT |
| `register` | New WordPress user successfully registered |
| `auth` | User authenticated and received a JWT |
| `delete_user` | WordPress user account deleted via the API |
| `reset_password_request` | Password reset code requested |
| `reset_password` | Password successfully changed |

#### Timeout (seconds)

How long the plugin waits for the endpoint to respond. Since version 4.1.0, the maximum is `30` seconds, and `0` (the default) also means `30` seconds, so a slow or unreachable endpoint can never hang a login or registration request.

---

### Custom Headers

Add any number of custom HTTP headers to the webhook request. This is useful for passing authentication tokens or content-type hints to the receiving service.

Example:
```
X-Secret-Token : my-shared-secret
Content-Type   : application/json
```

---

### Custom Payload

By default, the plugin sends a standard JSON payload. To override it, enter a JSON template in the **Custom Payload** textarea.

Use the following template variables - they are replaced at delivery time with real values:

| Variable | Description |
| :------- | :---------- |
| `{{user_id}}` | WordPress user ID of the user involved in the event |
| `{{user_email}}` | Email address of the user |
| `{{event}}` | The event name that triggered the webhook (for example, `login`) |

Example custom payload:

```json
{
  "user_id": "{{user_id}}",
  "email": "{{user_email}}",
  "event": "{{event}}",
  "source": "my-wordpress-site"
}
```

Leave the field blank to use the default payload.

Since version 4.3.1, webhooks with a JSON body (the default payload or a JSON template) are sent with `Content-Type: application/json`. Before 4.3.1 they were sent as `application/x-www-form-urlencoded`. A `Content-Type` header set in **Custom Headers** is still used as is.

---

## Webhook Logs

![Webhook Call Log](/assets/images/screenshots/logs/webhook-call-log.png)

Every outgoing webhook request is logged. View the log under **Settings → Simple JWT Login → Webhooks → Logs**.

Each log entry shows:
- The webhook URL that was called
- The HTTP method used
- The event that triggered it
- The response status code
- The timestamp

:::tip
Webhook logs help you debug delivery failures. If a webhook is not reaching your endpoint, check the log for the HTTP status code returned by your server.
:::

---

## Delivery Behavior

Webhook HTTP calls are dispatched **after the API response is sent to the client** - they never block or delay the response your app receives.

The plugin uses PHP's `fastcgi_finish_request()` to flush the response to the client first, then process all queued webhooks in the same PHP process. If that function is unavailable (see table below), webhooks are processed synchronously before the response is returned, which adds latency equal to the total time of all outgoing HTTP calls.

| Server environment | Async delivery |
| :--- | :--- |
| **nginx + PHP-FPM** (standard nginx setup) | Yes - response flushed before HTTP calls are made |
| **Apache + PHP-FPM** (`mod_proxy_fcgi`) | Yes - response flushed before HTTP calls are made |
| **Apache + `mod_php`** | No - webhooks block the response |
| **LiteSpeed / OpenLiteSpeed** | Depends on version - generally no |

:::tip
If your site runs on Apache with `mod_php` and you have slow webhook endpoints, consider keeping webhook payloads small and endpoints fast to avoid adding visible latency to your login/register API calls.
:::

---

## Security Recommendations

- Use **HTTPS** endpoints only - avoid sending event data over plain HTTP.
- Pass a shared secret in a custom header (for example, `X-Webhook-Secret`) and verify it on the receiving side to ensure the request originated from your site.
- Validate the payload on the receiver before acting on it.

---

## Example - Notify Slack on User Registration

1. Create a Slack Incoming Webhook URL in your Slack workspace.
2. In the plugin, add a new webhook with that URL.
3. Set the method to `POST`.
4. Enable the `register` event.
5. Set a custom payload:

```json
{
  "text": "New user registered: {{user_email}}"
}
```

Slack displays the message in your chosen channel each time a new user registers.

## Next steps

- [Review events in the audit logs](./AuditLogs.md)
- [Run custom PHP with hooks](./Hooks.md)
