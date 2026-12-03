# Laravel Plunk

#1 Laravel mail transport for [Plunk](https://useplunk.com) with event tracking and email verification, compatible with native PHP. Works with both the official Plunk service and self-hosted instances.

## Requirements

- PHP 8.2+
- Laravel 10, 11, 12, or 13

## Installation

```bash
composer require marceloeatworld/plunk-laravel
```

Publish the config file:

```bash
php artisan vendor:publish --tag="plunk-config"
```

## Configuration

Add the Plunk mailer to `config/mail.php`:

```php
'mailers' => [
    // ... other mailers

    'plunk' => [
        'transport' => 'plunk',
    ],
],
```

Add to your `.env`:

```env
MAIL_MAILER=plunk
PLUNK_API_KEY=sk_your_secret_key
PLUNK_PUBLIC_API_KEY=pk_your_public_key
```

`PLUNK_PUBLIC_API_KEY` is only needed for event tracking. Leave it out if you don't call `trackEvent()`.

The package calls `https://next-api.useplunk.com` by default. If your `.env` still sets `PLUNK_API_URL=https://api.useplunk.com`, remove that line: the old Plunk API is discontinued and answers every request with HTTP 410.

For self-hosted Plunk, point the package at your API subdomain:

```env
PLUNK_API_URL=https://api.yourdomain.com
```

`PLUNK_API_ENDPOINT` defaults to `/v1/send`. Only set it if your instance serves the API under a path prefix (for example `/api/v1/send`).

## Usage

### Sending Emails (Laravel Mail)

Use Laravel's mail system as usual -- emails are sent through Plunk automatically:

```php
Mail::to('user@example.com')->send(new WelcomeMail());
```

Attachments, inline images, CC, BCC, and reply-to are all supported:

```php
Mail::to('user@example.com')
    ->cc('manager@example.com')
    ->bcc('audit@example.com')
    ->send(new InvoiceMail());
```

Images embedded with `$message->embed()` in a Blade view are sent as inline attachments, so their `cid:` references display in the email body.

### Direct API Access (Facade)

Use the `Plunk` facade for direct API access:

```php
use MarceloEatWorld\PlunkLaravel\Facades\Plunk;

// Send email directly
Plunk::sendEmail('user@example.com', 'Welcome', '<h1>Hello!</h1>', [
    'from' => ['name' => 'Your App', 'email' => 'hello@yourdomain.com'],
    'reply' => 'support@yourdomain.com',
]);

// Send with a Plunk template (the template ID is a UUID from your dashboard)
Plunk::sendTemplate('user@example.com', '3f2a8c1e-5b7d-4e9a-8c6f-1d2e3b4a5c6d', [
    'name' => 'John',
    'action_url' => 'https://app.example.com/verify',
]);
```

`from` takes a plain address or `['name' => ..., 'email' => ...]`. The separate `name` option still works but Plunk marks it as deprecated.

### Scheduling and Throttling

Pass Plunk's `delivery` object to `sendEmail()` or `sendTemplate()`:

```php
// Send tomorrow at 9:00 UTC (at most 30 days ahead)
Plunk::sendEmail('user@example.com', 'Reminder', '<p>Your trial ends soon.</p>', [
    'from' => 'hello@yourdomain.com',
    'delivery' => ['at' => now()->addDay()->setTime(9, 0)->toIso8601String()],
]);

// Send this template to a recipient at most once every 24 hours
Plunk::sendTemplate('user@example.com', '3f2a8c1e-5b7d-4e9a-8c6f-1d2e3b4a5c6d', [], [
    'delivery' => ['throttle' => '24h'],
]);
```

### Avoiding Duplicate Sends

Pass an `idempotencyKey` and Plunk runs the request at most once, even if your code retries it. A reused key gets HTTP 409 instead of a second email. Keys expire after 24 hours.

```php
Plunk::sendEmail('user@example.com', 'Your receipt', $html, [
    'from' => 'billing@yourdomain.com',
    'idempotencyKey' => "receipt-order-{$order->id}",
]);

Plunk::trackEvent('user@example.com', 'order_paid', ['total' => 49], idempotencyKey: "order-paid-{$order->id}");
```

### Event Tracking

Track events to trigger automations and segment contacts. Plunk's `/v1/track` endpoint only accepts public keys, so this needs `PLUNK_PUBLIC_API_KEY` set; without it, `trackEvent()` throws a `RuntimeException`.

```php
Plunk::trackEvent('user@example.com', 'signed_up', [
    'plan' => 'pro',
    'source' => 'landing_page',
]);
```

### Email Verification

Verify email addresses before sending:

```php
$result = Plunk::verifyEmail('user@example.com');

if ($result['data']['valid']) {
    // Email is valid
}
```

### Multiple Recipients with Names

```php
Plunk::sendEmail(
    [
        'alice@example.com',
        ['name' => 'Bob Smith', 'email' => 'bob@example.com'],
    ],
    'Team Update',
    '<p>Hello team!</p>',
);
```

### Attachments (Direct API)

```php
Plunk::sendEmail('user@example.com', 'Your Invoice', '<p>Attached.</p>', [
    'from' => 'billing@yourdomain.com',
    'attachments' => [
        [
            'filename' => 'invoice.pdf',
            'content' => base64_encode(file_get_contents('/path/to/invoice.pdf')),
            'contentType' => 'application/pdf',
        ],
    ],
]);
```

`sendTemplate()` accepts the same `attachments` option. Plunk allows up to 10 attachments and 10 MB per email.

## Testing

```bash
composer test
```

## Credits

- [Marcelo EatWorld](https://github.com/MarceloEatWorld)

## License

The MIT License (MIT). See [LICENSE.md](LICENSE.md) for details.
