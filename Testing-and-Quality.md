# Testing and Quality

## Test Strategy

The repository uses three complementary layers:

1. Unit tests (`tests/Unit`) with Brain\Monkey and Mockery
2. Integration tests (`tests/Integration`) with WordPress Test Suite
3. E2E tests (`tests/e2e`) with Playwright + `@wordpress/env`

Current test file counts:
- Unit test files: `31`
- Integration test files: `24`
- PHP test files total: `55`
- E2E spec files: `5`

Source files:
- `src/` PHP files: `31`

## PHPUnit Layout

Configuration:
- `phpunit.xml.dist`
- Test bootstrap: `tests/bootstrap.php`

Suites:
- `unit`
- `integration`

Bootstrap behavior:
- Always defines `ABSPATH` for source guards
- Loads WP Test Suite only when integration suite is detected
- Loads plugin through `muplugins_loaded` in integration mode

## Unit Testing (Brain\Monkey)

Focus:
- Isolated business logic
- Hook and WP function interaction contracts
- Architectural constraints (no singleton/static/final patterns)

Command:
- `composer test:unit`

## Integration Testing (WP Test Suite)

Focus:
- Real WordPress APIs (options, transients, cron, admin pages)
- DB-level and hook-level behavior
- End-to-end flow inside WP runtime (excluding browser)

Setup:
- `composer install-wp-tests`

Command:
- `composer test:integration`

## E2E Testing (Playwright)

Tech stack:
- `@playwright/test`
- `@wordpress/env` (Docker WordPress)

Viewport projects:
- Local: desktop, tablet, mobile
- CI: desktop only

Key config:
- `workers: 1`
- `timeout: 30s local / 60s CI`
- `retries: 1 local / 2 CI`

Commands:
- `npm run env:start`
- `bash bin/e2e-setup.sh`
- `npm run test:e2e`
- `npm run env:stop`

## Static Analysis and Coding Standards

PHPCS:
- Config: `.phpcs.xml.dist`
- Standards: WordPress + WordPress-Extra + WordPress-Docs + PHPCompatibilityWP
- Command: `composer phpcs`

PHPStan:
- Level: 6
- Config: `phpstan.neon`
- WordPress extension: `szepeviktor/phpstan-wordpress`
- Command: `composer analyse`

## Coverage and Quality Gates

Coverage commands:
- `composer test:coverage`
- `composer test:coverage:unit`
- `composer test:coverage:integration`

Codecov configuration:
- `codecov.yml`
- Separate flags: `unit`, `integration`
- Project target: 95%

## Local Matrix Script

Script: `bin/test-matrix.sh`

Capabilities:
- PHP matrix `7.4` to `8.5`
- Runs PHPCS + PHPStan + PHPUnit
- Optional E2E execution
- Supports sequential or parallel modes

Useful modes:
- `composer test:matrix`
- `bin/test-matrix.sh --parallel`
- `bin/test-matrix.sh --php 8.3`
- `bin/test-matrix.sh --tests-only`
- `bin/test-matrix.sh --e2e-only`
