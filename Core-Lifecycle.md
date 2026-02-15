# Core Lifecycle

## Activation

`src/Core/Activator.php` (`activate()`):
- set opzione `ops_health_activated_at` (solo prima attivazione)
- set opzione `ops_health_version`
- registra intervallo cron custom `every_15_minutes`
- schedula hook usando costante `Scheduler::HOOK_NAME` (`ops_health_run_checks`) se assente
- intervallo preso da costante `Scheduler::INTERVAL` (`every_15_minutes`)

## Runtime Init

`src/Core/Plugin.php` (`init()`):
- registra menu admin
- registra dashboard widget
- registra enqueue styles per HealthScreen
- registra scheduler hooks

## Scheduler Runtime

`src/Services/Scheduler.php`:
- hook cron: `ops_health_run_checks` (costante `HOOK_NAME`)
- intervallo: `every_15_minutes` (costante `INTERVAL`)
- self-healing throttled via transient `ops_health_cron_check` (1h)
- `run_checks()`:
  - legge risultati precedenti (se AlertManager presente)
  - esegue `run_all()`
  - passa `(current, previous)` ad AlertManager
  - protegge cron con `catch (\Throwable)`

## Deactivation

`src/Core/Activator.php` (`deactivate()`):
- rimuove cron hook `ops_health_run_checks`
- preserva i dati plugin

## Uninstall

### Classe Uninstaller

`src/Core/Uninstaller.php`

Il metodo `uninstall()` rileva il tipo di installazione e dispatcha:

```
uninstall()
├── is_multisite() → uninstall_network()
│   └── per ogni blog: switch_to_blog() → uninstall_single() → restore_current_blog()
└── else → uninstall_single()
```

`uninstall_network()` usa `get_sites( [ 'fields' => 'ids' ] )` per ottenere tutti i blog ID della rete, poi itera con `switch_to_blog()`/`restore_current_blog()` eseguendo `uninstall_single()` per ciascun blog.

Pulizia eseguita da `uninstall_single()`:
- options plugin (`ops_health_activated_at`, `ops_health_version`, `ops_health_latest_results`, `ops_health_alert_settings`, `ops_health_alert_log`)
- cron hook (`ops_health_run_checks`) via `wp_clear_scheduled_hook()`
- transient fissi (`ops_health_cron_check`, `ops_health_admin_notice`, `ops_health_alert_notice`)
- transient dinamici cooldown via query `$wpdb` (`LIKE _transient_ops_health_alert_cooldown_%`)

### Wrapper uninstall.php

`uninstall.php` ha tre rami:

1. **Autoloader disponibile**: carica `Uninstaller` e delega (gestisce multisite internamente)
2. **Fallback multisite** (`elseif is_multisite()`): iterazione blog inline con variabili `$ops_health_` prefissate
3. **Fallback single-site** (`else`): pulizia inline diretta

Il guard `WP_UNINSTALL_PLUGIN` garantisce che il file venga eseguito solo durante la disinstallazione WordPress.

Per approfondimenti sul supporto multisite, vedi [Multisite Support](Multisite-Support).
