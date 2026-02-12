# Health Checks

I check sono registrati in `config/bootstrap.php` e orchestrati da `CheckRunner`.

## Contratto Comune

`src/Interfaces/CheckInterface.php`
- `run(): array`
- `get_id(): string`
- `get_name(): string`
- `is_enabled(): bool`

Output standard (per check):
- `status` (`ok|warning|critical`)
- `message`
- `details` (array)
- `duration` (secondi)

## Database Check (`database`)

File: `src/Checks/DatabaseCheck.php`
- query `SELECT 1`
- soglia slow query: `0.5s`
- `critical` su errori connessione/query
- redazione errori `$wpdb->last_error` via `RedactionInterface`

## Error Log Check (`error_log`)

File: `src/Checks/ErrorLogCheck.php`
- risolve path da `WP_DEBUG_LOG` o `ini_get('error_log')`
- rifiuta symlink (hardening)
- tail efficiente (max bytes/righe)
- lock condiviso `flock(LOCK_SH)`
- classifica severità (`fatal`, `parse`, `warning`, `notice`, `deprecated`, `strict`, `other`)
- campioni recenti redatti

## Redis Check (`redis`)

File: `src/Checks/RedisCheck.php`
- verifica estensione Redis
- connect/auth/select DB
- smoke test `SET/GET/DEL`
- chiave smoke test univoca per run (`ops_health_smoke_test_<uniqid>`)
- soglia lentezza: `100ms`
- graceful degradation: fallimenti -> `warning` (Redis opzionale)

## Disk Check (`disk`)

File: `src/Checks/DiskCheck.php`
- percentuale spazio libero
- `WARNING_THRESHOLD = 20`
- `CRITICAL_THRESHOLD = 10`
- dettagli bytes free/total + percent

## Versions Check (`versions`)

File: `src/Checks/VersionsCheck.php`
- include stato aggiornamenti WordPress core/plugin/theme
- `core update` -> `critical`
- `plugin/theme update` -> `warning`
- PHP raccomandato: `8.3`
- fallback resiliente se funzioni update non disponibili
