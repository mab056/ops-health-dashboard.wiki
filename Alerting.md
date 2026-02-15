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

POST JSON con firma HMAC opzionale.

**Flusso HMAC:**

1. Il body array viene serializzato a JSON string **una sola volta** con `json_encode()`
2. La firma HMAC SHA-256 viene calcolata sulla stringa serializzata
3. La stringa pre-serializzata (non l'array) viene passata a `HttpClient::post()` per evitare una doppia serializzazione che causerebbe discrepanze nella firma
4. L'header `X-OpsHealth-Signature` contiene il valore `sha256=<hash>`

```php
// In WebhookChannel::send()
$raw_body = json_encode( $payload );
$signature = hash_hmac( 'sha256', $raw_body, $secret );
$headers['X-OpsHealth-Signature'] = $signature;

// Passa la stringa, non l'array
$result = $this->http_client->post( $url, $raw_body, $headers );
```

Nota: `HttpClientInterface::post()` accetta `array|string` come body (documentato in PHPDoc, senza type hint PHP per compatibilità 7.4). Quando riceve un array lo serializza internamente; quando riceve una stringa la invia così com'è.

**Verifica HMAC lato consumer:**

```php
$raw_body = file_get_contents( 'php://input' );
$secret   = 'your-webhook-secret';
$expected = 'sha256=' . hash_hmac( 'sha256', $raw_body, $secret );

if ( ! hash_equals( $expected, $_SERVER['HTTP_X_OPSHEALTH_SIGNATURE'] ) ) {
    http_response_code( 403 );
    exit( 'Invalid signature' );
}

$payload = json_decode( $raw_body, true );
// ... gestisci l'alert
```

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
