# Connect this application to egate

egate is an HTTP email gateway. Use your application's existing HTTP client; no egate SDK or provider key is required.

## Gateway and credentials

- Gateway base URL: `https://egate.englandsoftware.com`
- Email endpoint: `POST https://egate.englandsoftware.com/v1/email`
- Health check: `GET https://egate.englandsoftware.com/healthz`

An egate administrator signs in at `https://egate.englandsoftware.com/login`, registers this application, and configures its sender, recipient, and subject under **Outbound email settings**. The administrator gives you its `eg_...` app key, displayed only once. If the key is lost or revoked, register a replacement app and update the calling application's secret.

Set `EGATE_HOST=https://egate.englandsoftware.com` and `EGATE_API_KEY` in server-side configuration. Never commit, log, or expose the key to browser code. On the egate server, `EGATE_HOST` is a separate listen-address setting.

## Send a message

Make an HTTP `POST` request to `https://egate.englandsoftware.com/v1/email` with these headers:

```http
Authorization: Bearer <EGATE_API_KEY>
Content-Type: application/json
Accept: application/json
```

The JSON object accepts `text_body` and `html_body`. At least one must contain content. Send both when available. The calling application does not send `from`, `to`, `subject`, or `reply_to`; egate uses the settings for its app key.

```sh
curl 'https://egate.englandsoftware.com/v1/email' \
  -H "Authorization: Bearer $EGATE_API_KEY" \
  -H 'Content-Type: application/json' \
  -d '{"text_body":"Welcome to Example.","html_body":"<p>Welcome to Example.</p>"}'
```

The gateway accepts one JSON object per request, up to 1 MiB. The calling app may send `X-Egate-Client-IP` with a validated visitor IP for this app's per-IP allowance. A valid request returns `200 OK` with `{"status":"accepted"}` whether queued or silently suppressed by the app's limit. This confirms receipt, not provider delivery. Invalid JSON, unsupported fields, or a missing body returns `400`; a missing, invalid, or revoked key returns `401`; an app without outbound settings returns `409`; a queue failure returns `503`. Treat non-2xx as failed acceptance. Set a timeout and investigate an uncertain response before resending, since egate may already have accepted it. Egate retries temporary provider failures and removes jobs and IP records after 24 hours.

## Instructions for a coding assistant

Inspect the application's existing email events and configuration. Add `EGATE_API_KEY` as a server-side secret and set `EGATE_HOST` to the base URL above. Send the message body through egate using the application's standard HTTP client and the contract in this document. Preserve existing email content and error handling expectations. Keep credentials out of source control and client bundles. Test against a mock HTTP server. Route the application's email through egate instead of calling Resend directly.
