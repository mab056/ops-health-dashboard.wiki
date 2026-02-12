# Data Model (Options, Transients, Cron)

## Overview

Persistence model uses:
- WordPress Options API for durable state
- WordPress Transients API for short-lived control/notice/cooldown data
- WP-Cron for scheduled checks

Primary references:
- `src/Services/Storage.php`
- `src/Services/Scheduler.php`
- `src/Services/AlertManager.php`
- `src/Core/Activator.php`
- `src/Core/Uninstaller.php`

## Options Keys

Storage prefix is `ops_health_`.

Main options currently used:
- `ops_health_activated_at`
- `ops_health_version`
- `ops_health_latest_results`
- `ops_health_alert_settings`
- `ops_health_alert_log`

Notes:
- `Storage::set()` uses `update_option(..., false)` (`autoload = false`)
- `latest_results` is written by `CheckRunner::run_all()`
- `alert_settings` is written by `AlertSettings::process_actions()`
- `alert_log` is written by `AlertManager::log_alert()`

## Latest Results Shape

Stored in `ops_health_latest_results` as associative array keyed by check id.

Expected per-check payload:
- `status` (`ok|warning|critical|unknown` fallback in UI)
- `message`
- `details` (array)
- `duration` (seconds)
- `name` (injected by `CheckRunner`)

## Alert Settings Shape

Stored in `ops_health_alert_settings`:

```php
[
  'email' => ['enabled' => bool, 'recipients' => string],
  'webhook' => ['enabled' => bool, 'url' => string, 'secret' => string],
  'slack' => ['enabled' => bool, 'webhook_url' => string],
  'telegram' => ['enabled' => bool, 'bot_token' => string, 'chat_id' => string],
  'whatsapp' => ['enabled' => bool, 'webhook_url' => string, 'phone_number' => string, 'api_token' => string],
  'cooldown_minutes' => int,
]
```

## Alert Log Shape

Stored in `ops_health_alert_log` (max 50 entries):

```php
[
  [
    'check_id' => string,
    'status' => string,
    'channels' => string[],
    'errors' => array,
    'success' => bool,
    'timestamp' => int,
  ],
]
```

## Transients

Fixed transient keys:
- `ops_health_cron_check` (scheduler self-healing throttle, 1 hour)
- `ops_health_admin_notice` (Health Dashboard PRG notice)
- `ops_health_alert_notice` (Alert Settings PRG notice)

Dynamic transient keys:
- `ops_health_alert_cooldown_<check_id>`

WordPress stores dynamic transients as paired options:
- `_transient_ops_health_alert_cooldown_%`
- `_transient_timeout_ops_health_alert_cooldown_%`

These are purged on uninstall via SQL `LIKE` cleanup.

## Cron Model

Hook and interval constants:
- Hook: `ops_health_run_checks` (`Scheduler::HOOK_NAME`)
- Interval key: `every_15_minutes` (`Scheduler::INTERVAL`)
- Interval duration: `15 * MINUTE_IN_SECONDS`

Lifecycle:
- Activation schedules event if missing
- Runtime `register_hooks()` re-adds schedule if missing (self-healing)
- Deactivation clears scheduled hook
- Uninstall clears scheduled hook

## Uninstall Cleanup Contract

`Uninstaller::uninstall()` executes:
1. Delete plugin options
2. Clear cron hook
3. Delete fixed transients
4. Delete dynamic cooldown transients via `$wpdb->prepare()` query

Fallback behavior exists in `uninstall.php` if Composer autoload is unavailable.
