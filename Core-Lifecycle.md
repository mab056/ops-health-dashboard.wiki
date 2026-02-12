# Core Lifecycle

## Activation

`src/Core/Activator.php` (`activate()`):
- set opzione `ops_health_activated_at` (solo prima attivazione)
- set opzione `ops_health_version`
- registra intervallo cron custom `every_15_minutes`
- schedula hook `ops_health_run_checks` se assente

## Runtime Init

`src/Core/Plugin.php` (`init()`):
- registra menu admin
- registra dashboard widget
- registra enqueue styles per HealthScreen
- registra scheduler hooks

## Scheduler Runtime

`src/Services/Scheduler.php`:
- hook cron: `ops_health_run_checks`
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

- Wrapper: `uninstall.php`
- Classe: `src/Core/Uninstaller.php`

Pulizia eseguita:
- options plugin
- transient fissi
- transient dinamici cooldown (`LIKE _transient_ops_health_alert_cooldown_%`)
- cron hook plugin

Fallback robusto:
- se `vendor/autoload.php` manca, `uninstall.php` esegue pulizia inline senza classe
