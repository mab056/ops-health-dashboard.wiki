# Health Checks

Checks are registered in `config/bootstrap.php` and orchestrated by `CheckRunner`.

## Common Contract

`src/Interfaces/CheckInterface.php`
- `run(): array`
- `get_id(): string`
- `get_name(): string`
- `is_enabled(): bool`

Standard output (per check):
- `status` (`ok|warning|critical`)
- `message`
- `details` (array)
- `duration` (seconds)

## Database Check (`database`)

File: `src/Checks/DatabaseCheck.php`
- query `SELECT 1`
- slow query threshold: `0.5s`
- `critical` on connection/query errors
- DB error redaction `$wpdb->last_error` via `RedactionInterface`

## Error Log Check (`error_log`)

File: `src/Checks/ErrorLogCheck.php`
- resolves path from `WP_DEBUG_LOG` or `ini_get('error_log')`
- rejects symlinks (hardening)
- efficient tail (max bytes/lines)
- shared lock `flock(LOCK_SH)`
- severity classification (`fatal`, `parse`, `warning`, `notice`, `deprecated`, `strict`, `other`)
- recent samples redacted

## Redis Check (`redis`)

File: `src/Checks/RedisCheck.php`
- verifies Redis extension
- connect/auth/select DB
- smoke test `SET/GET/DEL`
- unique smoke test key per run (`ops_health_smoke_test_<uniqid>`)
- slowness threshold: `100ms`
- graceful degradation: failures -> `warning` (Redis is optional)

## Disk Check (`disk`)

File: `src/Checks/DiskCheck.php`
- free space percentage
- `WARNING_THRESHOLD = 20`
- `CRITICAL_THRESHOLD = 10`
- details include bytes free/total + percent

## Versions Check (`versions`)

File: `src/Checks/VersionsCheck.php`
- includes WordPress core/plugin/theme update status
- `core update` -> `critical`
- `plugin/theme update` -> `warning`
- recommended PHP: `8.3`
- resilient fallback if update functions are unavailable
