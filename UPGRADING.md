# Upgrading from v1.x to v2.0

v2.0 splits Plunk's secret and public API keys so that each endpoint is called with the correct credential. Plunk's `/v1/track` endpoint only accepts public keys (`pk_*`); v1 sent the secret key to every endpoint and got 401s back from tracking.

## Breaking changes

### `PlunkService` constructor now takes two keys

If you instantiate `PlunkService` manually:

```php
// v1
new PlunkService($secretKey, $baseUrl, $endpoint);

// v2
new PlunkService($secretKey, $publicKey, $baseUrl, $endpoint);
```

`$publicKey` is `?string` — pass `null` if you don't use event tracking.

If you use the Laravel service container (the standard path), set the new env var and you're done:

```env
PLUNK_PUBLIC_API_KEY=pk_xxxxxxxxxxxx
```

### `trackEvent()` now requires a public key

`/v1/track` only accepts `pk_*` keys. Calling `trackEvent()` without `PLUNK_PUBLIC_API_KEY` set throws a `RuntimeException` with a clear message. Set the env var to fix.

If you don't use `trackEvent()`, nothing changes — `sendEmail()`, `sendTemplate()`, and `verifyEmail()` continue to use the secret key, and the `mail.default=plunk` transport is unaffected.

### Default API URL is now `https://next-api.useplunk.com`

Plunk discontinued `https://api.useplunk.com`; it now answers every request with HTTP 410. The package default moved to `https://next-api.useplunk.com`. If your `.env` sets `PLUNK_API_URL=https://api.useplunk.com`, delete that line or point it at the new host.

Current self-hosted instances serve the API at the root of their API subdomain, so `PLUNK_API_URL=https://api.yourdomain.com` with no `PLUNK_API_ENDPOINT` override is enough.

### Sender name goes inside `from`

The mail transport now sends `"from": {"name": "...", "email": "..."}` instead of a separate `name` field, which Plunk has deprecated. This package targets the current Plunk API; if you self-host the discontinued Plunk v1, stay on v1.x of this package.

## New in v2.0

- Inline images embedded with `$message->embed()` are sent with `disposition: inline` and their `contentId`, so `cid:` references display.
- `sendEmail()` and `sendTemplate()` accept a `delivery` option for scheduled sends and throttling.
- `sendEmail()`, `sendTemplate()` (`idempotencyKey` option) and `trackEvent()` (`$idempotencyKey` argument) can send an `Idempotency-Key` header.
- `sendTemplate()` accepts `attachments`.

## Endpoint → key map

| Method            | Endpoint     | Key   |
|-------------------|--------------|-------|
| `sendEmail()`     | `/v1/send`   | `sk_*` |
| `sendTemplate()`  | `/v1/send`   | `sk_*` |
| `trackEvent()`    | `/v1/track`  | `pk_*` |
| `verifyEmail()`   | `/v1/verify` | `sk_*` |
