# Security

## Security Model

The plugin follows defense-in-depth across admin actions, data handling, and outbound HTTP:

- Capability checks on admin pages (`manage_options`)
- CSRF protection with nonce verification
- Input sanitization and output escaping
- Sensitive data redaction before persistence/rendering
- Anti-SSRF hardening for all outbound HTTP channels

Primary references:
- `SECURITY.md`
- `src/Services/HttpClient.php`
- `src/Services/Redaction.php`
- `src/Admin/HealthScreen.php`
- `src/Admin/AlertSettings.php`

## Admin Access and CSRF

Health Dashboard actions:
- Nonce action: `ops_health_admin_action`
- Nonce field: `_ops_health_nonce`
- Capability check: `current_user_can('manage_options')`

Alert Settings actions:
- Nonce action: `ops_health_alert_settings`
- Nonce field: `_ops_health_alert_nonce`
- Capability check: `current_user_can('manage_options')`

Both pages use PRG (`wp_safe_redirect`) after POST.

## Input Sanitization and Output Escaping

Input sanitization patterns in use:
- `sanitize_text_field`
- `esc_url_raw`
- `absint`
- `is_email` (channel-level validation)

Output escaping patterns in use:
- `esc_html`
- `esc_attr`
- `esc_url`

## Sensitive Data Redaction

`Redaction` service sanitizes diagnostics before storage or rendering.

Covered classes of sensitive data:
- DB credentials and WP salts
- API keys, tokens, bearer strings
- Password values and URL credentials
- Emails and IP addresses (IPv4 and IPv6 patterns)
- Filesystem paths (`ABSPATH`, `WP_CONTENT_DIR`, `/home/<user>`)

Integrated in:
- `CheckRunner` exception messages
- `DatabaseCheck` DB errors
- `ErrorLogCheck` sample lines
- `RedisCheck` host/error messages
- `AlertManager` channel error log entries

## Anti-SSRF (Outbound HTTP)

All HTTP channels (`Webhook`, `Slack`, `Telegram`, `WhatsApp`) use `HttpClient`.

Hardening controls:
- Allowed schemes: `http`, `https`
- Allowed ports: `80`, `443`
- Host resolution required
- Private/reserved IPv4 ranges blocked
- Loopback, link-local, `0.0.0.0` blocked
- IPv6 rejected as safe-fail in current resolver strategy
- Redirects disabled (`redirection = 0`)
- Timeout set to 5 seconds
- Only `2xx` responses are success
- DNS pinning with `CURLOPT_RESOLVE` via `http_api_curl`

## Channel-Specific Hardening

- Telegram: HTML escaping (`htmlspecialchars`) for interpolated values
- Slack: mrkdwn escaping for user-derived text
- Email: recipient validation with `is_email`
- WhatsApp: E.164 phone validation (`/^\+[1-9]\d{6,14}$/`)
- Webhook: optional HMAC signature (`X-OpsHealth-Signature`)

## Alerting Resilience Controls

- Per-check cooldown transient set before dispatch
- Recovery alerts bypass cooldown
- Per-channel `try/catch` isolation in `AlertManager`
- Scheduler wraps alert processing in `catch (\Throwable)`

## Uninstall and Data Hygiene

Uninstall removes plugin-owned data:
- Options
- Transients (fixed and dynamic cooldown)
- Cron hook

References:
- `uninstall.php`
- `src/Core/Uninstaller.php`
