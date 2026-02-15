# Roadmap

## Overview

Milestones M0-M6 are complete (v0.6.1). The following milestones extend the plugin with extensibility, a REST API, and WP-CLI support.

Execution order: M7 -> M8 -> M9 (sequential, each builds on the previous).

---

## M7 (v0.7.0): Extensibility API

**Goal:** Make the plugin extensible via standard WordPress hooks/filters + integrate with WordPress Site Health.

### Hooks and Filters

| Hook | Type | Location | Purpose |
|------|------|----------|---------|
| `ops_health_register_checks` | action | `config/bootstrap.php` | Register custom health checks |
| `ops_health_register_channels` | action | `config/bootstrap.php` | Register custom alert channels |
| `ops_health_check_results` | filter | `CheckRunner::run_all()` | Modify results before storage |
| `ops_health_checks_completed` | action | `CheckRunner::run_all()` | React after checks complete |
| `ops_health_alert_payload` | filter | `AlertManager::build_payload()` | Customize alert content |
| `ops_health_alert_sent` | action | `AlertManager::dispatch_to_channels()` | Per-channel audit logging |
| `ops_health_cron_interval` | filter | `Scheduler` | Configure check frequency |

### Third-Party Check Registration Example

```php
add_action( 'ops_health_register_checks', function( $runner ) {
    $runner->add_check( new My_Custom_Check() );
} );
```

### WordPress Site Health Integration

New class `src/Admin/SiteHealthIntegration.php`:
- Hooks into `site_status_tests` to add ops-health checks to the WordPress Site Health screen
- Hooks into `debug_information` to add an ops-health debug info section
- Constructor injection of `CheckRunnerInterface`

### Scope

- 1 new source file, 5 modified source files
- Estimated ~65-80 new tests

---

## M8 (v0.8.0): REST API + JSON Export + Check History

**Goal:** Expose plugin data via REST API, add downloadable JSON export, and store check history.

### REST API Endpoints

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| GET | `/wp-json/ops-health/v1/status` | Latest check results (cached) | `manage_options` |
| POST | `/wp-json/ops-health/v1/run` | Trigger check run (rate-limited) | `manage_options` |
| GET | `/wp-json/ops-health/v1/export` | Full diagnostic JSON (redacted) | `manage_options` |
| GET | `/wp-json/ops-health/v1/history` | Check history (last 24 runs) | `manage_options` |

### JSON Export

`ExportService` generates a redacted diagnostic snapshot:
- Latest check results
- System info (WordPress version, PHP version, active plugins)
- Alert log
- Plugin version and export timestamp

All sensitive data is processed through `RedactionInterface` before export.

### Check History

- Results appended to `ops_health_results_history` after each run
- Rolling window capped at 24 entries (configurable via `ops_health_history_limit` filter)
- Each entry: timestamp + full results array

### Admin UI

- "Export JSON" button added to the Health Dashboard page (next to "Run Now" / "Clear Cache")

### Scope

- 3 new source files (`ExportServiceInterface`, `ExportService`, `RestController`), 6 modified
- Estimated ~80-98 new tests

---

## M9 (v0.9.0): WP-CLI Integration

**Goal:** Full WP-CLI interface for headless/DevOps use, with monitoring-compatible exit codes.

### Commands

| Command | Description | Exit Codes |
|---------|-------------|------------|
| `wp ops-health status` | Show latest cached results | 0=ok, 1=warning, 2=critical |
| `wp ops-health run` | Trigger fresh check run | 0=ok, 1=warning, 2=critical |
| `wp ops-health export` | JSON diagnostic export | 0=success, 1=error |
| `wp ops-health list-checks` | List registered checks | 0=success |

### Features

- `--format=json|table|csv` on all commands (WP-CLI standard `format_items`)
- `--quiet` flag on `run` (exit code only, no output — for monitoring scripts)
- `--output=<file>` on `export` (default: stdout, pipe-friendly)
- Exit codes compatible with Nagios, Icinga, and Zabbix monitoring

### Implementation

New class `src/Cli/HealthCommand.php`:
- Constructor injection: `CheckRunnerInterface`, `ExportServiceInterface`
- Registered via `WP_CLI::add_command()` guarded by `defined('WP_CLI') && WP_CLI`
- `CheckRunnerInterface` extended with `get_checks(): array` for `list-checks`

### Scope

- 1 new source file, 4 modified source files
- Estimated ~58-70 new tests

---

## Summary

| Milestone | Version | New Source Files | Est. New Tests |
|-----------|---------|-----------------|----------------|
| M7 | 0.7.0 | 1 | ~65-80 |
| M8 | 0.8.0 | 3 | ~80-98 |
| M9 | 0.9.0 | 1 | ~58-70 |
| **Total** | | **5** | **~203-248** |

Post-M9 projection: ~36 source files, ~63 test files, ~1100+ PHP tests + ~60 E2E scenarios.

## Constraints

All milestones follow the same engineering standards as M0-M6:

- NO Singleton, NO Static, NO Final
- Constructor injection, interface-first, Container `share()`
- TDD: RED -> GREEN -> REFACTOR
- WPCS + PHPStan level 6
- PHP 7.4 compatibility
- Pattern enforcement tests for every new class
- 100% coverage target
