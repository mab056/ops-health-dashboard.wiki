# Architecture

## Principi Architetturali

Il progetto applica regole rigide:
- No singleton
- No metodi/proprietà statiche
- No classi/metodi final
- Dependency Injection via costruttore
- Design interface-first

## Entry Point e Bootstrap

1. `ops-health-dashboard.php`
- definisce costanti plugin
- verifica autoloader Composer
- registra hook activation/deactivation
- su `plugins_loaded` chiama `OpsHealthDashboard\\bootstrap()`

2. `config/bootstrap.php`
- crea `Container`
- registra `$wpdb` tramite `instance('wpdb', $wpdb)`
- registra binding condivisi (`share`) per servizi, checks, admin
- restituisce `new Plugin($container)`

## Container DI

`src/Core/Container.php`
- `bind(abstract, closure)` per istanze non condivise
- `share(abstract, closure)` per istanze condivise container-managed
- `instance(abstract, instance)` per oggetti già istanziati
- `make(abstract)` con rilevazione dipendenze circolari

## Orchestrazione Plugin

`src/Core/Plugin.php`
- `init()` idempotente con flag interno
- registra hook per:
  - Menu admin
  - Dashboard widget
  - HealthScreen styles enqueue
  - Scheduler cron

## Moduli Principali

- `Core`: lifecycle, container, orchestrazione
- `Interfaces`: contratti (`CheckInterface`, `StorageInterface`, ecc.)
- `Services`: logica applicativa (scheduler, runner, storage, redaction, http client, alert manager)
- `Checks`: health checks concreti
- `Channels`: canali alert concreti
- `Admin`: menu e pagine wp-admin

## Dependency Graph (alto livello)

- `Plugin` -> `Menu`, `DashboardWidget`, `HealthScreen`, `Scheduler`
- `Scheduler` -> `CheckRunnerInterface`, `AlertManagerInterface`
- `CheckRunner` -> `StorageInterface`, `RedactionInterface`, `CheckInterface[]`
- `AlertManager` -> `StorageInterface`, `RedactionInterface`, `AlertChannelInterface[]`
- `Webhook/Slack/Telegram/WhatsApp` -> `HttpClientInterface`
