# Alerting

## Componenti

- Manager: `src/Services/AlertManager.php`
- Contratti:
  - `AlertManagerInterface`
  - `AlertChannelInterface`
- Canali:
  - Email
  - Webhook
  - Slack
  - Telegram
  - WhatsApp

## Logica Alert

`AlertManager::process(current, previous)`:
- rileva cambiamenti stato per check
- niente alert se stato invariato
- first run: alert solo se stato iniziale != `ok`
- recovery (`ok`) bypassa cooldown

## Cooldown

- default: `3600` secondi
- configurabile da Alert Settings (`cooldown_minutes`)
- transient per-check: `ops_health_alert_cooldown_<check_id>`
- cooldown impostato prima del dispatch (anti-spam)

## Resilienza

- dispatch per-canale isolato con `try/catch \Throwable`
- errore di un canale non blocca altri
- scheduler protegge `process()` con `catch (\Throwable)`

## Alert Log

Storage key: `ops_health_alert_log`
- contiene storico sintetico invii
- limite a `50` entry (`MAX_LOG_ENTRIES`)

## Canali in dettaglio

### Email
- usa `wp_mail()`
- validazione destinatari con `is_email()`

### Webhook
- POST JSON
- firma HMAC opzionale: header `X-OpsHealth-Signature`

### Slack
- payload Block Kit
- escaping mrkdwn per input utente

### Telegram
- Bot API `sendMessage`
- `parse_mode=HTML`
- escaping via `htmlspecialchars`

### WhatsApp
- webhook generico provider-agnostic
- numero validato formato E.164
- supporto Bearer token opzionale
