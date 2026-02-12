# Admin UI

## Menu Structure

The plugin registers an `Ops Health` top-level menu with:

- `Ops -> Health Dashboard`
- `Ops -> Alert Settings`

File references:
- `src/Admin/Menu.php`
- `src/Admin/HealthScreen.php`
- `src/Admin/AlertSettings.php`
- `src/Admin/DashboardWidget.php`

## Health Dashboard Screen

Slug: `ops-health-dashboard`

Screen ID constant used for CSS guard:
- `HealthScreen::SCREEN_ID = toplevel_page_ops-health-dashboard`

Main behaviors:
- Renders latest check results from `CheckRunnerInterface::get_latest_results()`
- Shows a summary banner with worst-status logic (`critical > warning > ok`)
- Displays per-check cards in a CSS grid
- Handles two POST actions:
  - `run_now`: executes checks immediately
  - `clear_cache`: clears stored results

Security for actions:
- Nonce field: `_ops_health_nonce`
- Nonce action: `ops_health_admin_action`
- Capability required: `manage_options`
- PRG pattern via `wp_safe_redirect()`

Transient notice key:
- `ops_health_admin_notice`

## Alert Settings Screen

Slug: `ops-health-alert-settings`

Main behaviors:
- Stores all channel settings under `ops_health_alert_settings`
- Preserves existing secrets when password fields are submitted empty
- Uses password fields with empty `value` and masked placeholder (`********`)
- Uses PRG pattern to avoid double-submit

Security for actions:
- Nonce field: `_ops_health_alert_nonce`
- Nonce action: `ops_health_alert_settings`
- Capability required: `manage_options`

Transient notice key:
- `ops_health_alert_notice`

Configured channels in UI:
- Email (`enabled`, `recipients`)
- Webhook (`enabled`, `url`, `secret`)
- Slack (`enabled`, `webhook_url`)
- Telegram (`enabled`, `bot_token`, `chat_id`)
- WhatsApp (`enabled`, `webhook_url`, `phone_number`, `api_token`)
- Global cooldown (`cooldown_minutes`)

## Dashboard Widget

Widget ID:
- `ops_health_dashboard_widget`

Hook registration:
- `wp_dashboard_setup` for widget
- `admin_enqueue_scripts` for widget CSS

Behavior:
- Visible only for users with `manage_options`
- Computes global status with worst-status logic
- Shows check list and link to full dashboard

CSS:
- `assets/css/dashboard-widget.css`

## Styles and Screen Guards

Dedicated stylesheets:
- `assets/css/health-screen.css`
- `assets/css/dashboard-widget.css`

Enqueue guards:
- Health screen CSS only on `toplevel_page_ops-health-dashboard`
- Widget CSS only on `dashboard`

## UX Notes

HealthScreen visual model:
- Status summary banner (`ops-health-summary-*`)
- Card grid (`ops-health-checks`)
- Card status color markers (`ops-health-check-*`)

WordPress admin palette used:
- `ok`: `#00a32a`
- `warning`: `#dba617`
- `critical`: `#d63638`
- `unknown`: `#787c82`
