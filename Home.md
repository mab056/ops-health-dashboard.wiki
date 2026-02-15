# Ops Health Dashboard Wiki

Plugin WordPress production-grade per monitoraggio operativo: health checks automatici, dashboard admin, scheduling WP-Cron e alerting multi-canale.

## Panoramica Rapida

- Versione plugin: `0.6.1`
- Requisiti minimi: WordPress `5.8+`, PHP `7.4+`
- Check implementati: Database, Error Log, Redis, Disk, Versions
- Alerting: Email, Webhook, Slack, Telegram, WhatsApp
- Test: 574 unit (1336 assertions) + 322 integration (655 single-site / 684 multisite) + 46 E2E scenari (138 run locali su 3 viewport)
- Coverage: 100% classi, metodi, linee (unit + integration single-site + multisite combinati)
- Multisite: supporto completo uninstall e test

## Navigazione Wiki

- [Architecture](Architecture)
- [Core Lifecycle](Core-Lifecycle)
- [Health Checks](Health-Checks)
- [Alerting](Alerting)
- [Admin UI](Admin-UI)
- [Security](Security)
- [Data Model (Options, Transients, Cron)](Data-Model-(Options-Transients-Cron))
- [Multisite Support](Multisite-Support)
- [Testing and Quality](Testing-and-Quality)
- [CI/CD and Release](CI-CD-and-Release)
- [Development Workflow](Development-Workflow)

## Repository

- Codebase plugin: `/var/www/html/wp-content/plugins/ops-health-dashboard`
- Main plugin file: `ops-health-dashboard.php`
- Bootstrap DI: `config/bootstrap.php`

## Stato Attuale

Milestone `M0-M6` completate.

Elementi distintivi della baseline:
- DI container custom (`bind`, `share`, `instance`, `make`) con rilevazione dipendenze circolari
- Orchestrazione plugin idempotente
- Anti-SSRF hardening su tutte le richieste outbound
- AlertManager con cooldown per-check e isolamento errori per canale
- UI admin con CSS dedicato per HealthScreen e DashboardWidget
- Multisite: uninstall network con iterazione blog + fallback inline
