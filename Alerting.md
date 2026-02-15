# Alerting

## Components

- Manager: `src/Services/AlertManager.php`
- Contracts:
  - `AlertManagerInterface`
  - `AlertChannelInterface`
- Channels:
  - Email
  - Webhook
  - Slack
  - Telegram
  - WhatsApp

## Alert Logic

`AlertManager::process(current, previous)`:
- detects status changes per check
- no alert if status is unchanged
- first run: alert only if initial status != `ok`
- recovery (`ok`) bypasses cooldown

## Cooldown

- default: `3600` seconds
- configurable from Alert Settings (`cooldown_minutes`)
- per-check transient: `ops_health_alert_cooldown_<check_id>`
- cooldown set before dispatch (anti-spam)

## Resilience

- per-channel dispatch isolated with `try/catch \Throwable`
- one channel's error does not block others
- scheduler protects `process()` with `catch (\Throwable)`

## Alert Log

Storage key: `ops_health_alert_log`
- contains synthetic dispatch history
- limited to `50` entries (`MAX_LOG_ENTRIES`)

## Channel Details

### Email
- uses `wp_mail()`
- recipient validation with `is_email()`

### Webhook

JSON POST with optional HMAC signature.

**HMAC Flow:**

1. The body array is serialized to a JSON string **once** with `json_encode()`
2. The HMAC SHA-256 signature is computed on the serialized string
3. The pre-serialized string (not the array) is passed to `HttpClient::post()` to avoid double serialization that would cause signature mismatches
4. The `X-OpsHealth-Signature` header contains the value `sha256=<hash>`

```php
// In WebhookChannel::send()
$raw_body = json_encode( $payload );
$signature = hash_hmac( 'sha256', $raw_body, $secret );
$headers['X-OpsHealth-Signature'] = $signature;

// Pass the string, not the array
$result = $this->http_client->post( $url, $raw_body, $headers );
```

Note: `HttpClientInterface::post()` accepts `array|string` as body (documented in PHPDoc, without PHP type hint for 7.4 compatibility). When it receives an array it serializes internally; when it receives a string it sends it as-is.

**Consumer-side HMAC Verification:**

```php
$raw_body = file_get_contents( 'php://input' );
$secret   = 'your-webhook-secret';
$expected = 'sha256=' . hash_hmac( 'sha256', $raw_body, $secret );

if ( ! hash_equals( $expected, $_SERVER['HTTP_X_OPSHEALTH_SIGNATURE'] ) ) {
    http_response_code( 403 );
    exit( 'Invalid signature' );
}

$payload = json_decode( $raw_body, true );
// ... handle the alert
```

### Slack
- Block Kit payload
- mrkdwn escaping for user input

### Telegram
- Bot API `sendMessage`
- `parse_mode=HTML`
- escaping via `htmlspecialchars`

### WhatsApp
- provider-agnostic generic webhook
- phone number validated in E.164 format
- optional Bearer token support
