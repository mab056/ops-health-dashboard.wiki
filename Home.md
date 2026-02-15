# Ops Health Dashboard Wiki

Production-grade WordPress plugin for operational monitoring: automated health checks, admin dashboard, WP-Cron scheduling, and multi-channel alerting.

## Quick Overview

- Plugin version: `0.6.1`
- Minimum requirements: WordPress `5.8+`, PHP `7.4+`
- Implemented checks: Database, Error Log, Redis, Disk, Versions
- Alerting: Email, Webhook, Slack, Telegram, WhatsApp
- Tests: 574 unit (1336 assertions) + 322 integration (655 single-site / 684 multisite) + 46 E2E scenarios (138 local runs across 3 viewports)
- Coverage: 100% classes, methods, lines (unit + integration single-site + multisite combined)
- Multisite: full uninstall and testing support

## Wiki Navigation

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
- [Roadmap](Roadmap)

## Repository

- Plugin codebase: `/var/www/html/wp-content/plugins/ops-health-dashboard`
- Main plugin file: `ops-health-dashboard.php`
- DI bootstrap: `config/bootstrap.php`

## Current Status

Milestones `M0-M6` completed. See [Roadmap](Roadmap) for planned M7-M9.

Distinctive baseline elements:
- Custom DI container (`bind`, `share`, `instance`, `make`) with circular dependency detection
- Idempotent plugin orchestration
- Anti-SSRF hardening on all outbound requests
- AlertManager with per-check cooldown and per-channel error isolation
- Admin UI with dedicated CSS for HealthScreen and DashboardWidget
- Multisite: network uninstall with blog iteration + inline fallback
