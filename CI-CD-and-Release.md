# CI/CD and Release

## GitHub Actions Workflow

Main workflow file:
- `.github/workflows/ci.yml`

Pipeline triggers:
- `push` on `main`, `dev`
- `pull_request` on `main`, `dev`

Jobs:
1. PHPCS
2. PHPStan
3. PHPUnit matrix
4. E2E Playwright

## PHPCS Job

- Runs on Ubuntu latest
- PHP 8.3
- Composer dependency caching
- Executes `composer run-script phpcs`

## PHPStan Job

- Runs on Ubuntu latest
- PHP 8.3
- Composer dependency caching
- Executes `composer run-script analyse`

## PHPUnit Matrix Job

Matrix versions:
- `7.4`, `8.0`, `8.1`, `8.2`, `8.3`, `8.4`, `8.5`

Service:
- MySQL 5.7

Behavior:
- On non-8.3 versions: runs unit + integration suites
- On 8.3: runs coverage commands for unit + integration
- Uploads coverage artifacts to Codecov with flags:
  - `unit`
  - `integration`

## E2E Job

- PHP 8.3 + Node.js 20
- Installs Chromium with Playwright deps
- Starts `wp-env`
- Waits for WordPress readiness (up to 60 seconds)
- Creates E2E users (`bin/e2e-setup.sh`)
- Runs Playwright tests
- Uploads artifacts on failure:
  - `playwright-report/`
  - `test-results/`

## Coverage / Codecov

Configuration file:
- `codecov.yml`

Policy highlights:
- Require CI to pass
- Project target 95%, threshold 2%
- Patch target 90%
- Carryforward flags enabled for `unit` and `integration`

## Build and Packaging

Build script:
- `bin/build-zip.sh`

What it does:
- Reads version from `ops-health-dashboard.php`
- Creates `dist/ops-health-dashboard-<version>.zip`
- Copies production files only
- Installs production dependencies (`composer install --no-dev`)
- Prunes vendor test/dev metadata
- Uses `zip` CLI or PHP `ZipArchive` fallback

Includes in release bundle:
- Main plugin file
- `src/`, `config/`, `assets/`
- `uninstall.php`, `readme.txt`, `README.md`, `CHANGELOG.md`, `LICENSE`
- `vendor/` production subset

## Suggested Release Checklist

1. Run local matrix (`composer test:matrix`)
2. Verify `CHANGELOG.md` and plugin version are aligned
3. Build ZIP with `bin/build-zip.sh`
4. Smoke-test ZIP install on clean WordPress
5. Publish GitHub release and attach generated ZIP
