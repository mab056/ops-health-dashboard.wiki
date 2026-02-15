# Multisite Support

## Panoramica

Il plugin supporta sia installazioni **single-site** che **multisite** WordPress. La differenza principale riguarda la fase di uninstall: su una rete multisite, la pulizia dei dati viene eseguita per ogni blog della rete.

Cron, opzioni e transient sono per-blog nella architettura WordPress, quindi activation e deactivation non richiedono logica multisite specifica.

## Cosa Cambia in Multisite

| Fase | Single-site | Multisite |
|------|------------|-----------|
| Activation | `Activator::activate()` | Identico (cron e opzioni sono per-blog) |
| Deactivation | `Activator::deactivate()` | Identico |
| **Uninstall** | `Uninstaller::uninstall_single()` | `Uninstaller::uninstall_network()` → itera tutti i blog |

## Uninstall Network

`src/Core/Uninstaller.php`

Il metodo `uninstall()` rileva automaticamente il tipo di installazione:

```php
public function uninstall(): void {
    if ( is_multisite() ) {
        $this->uninstall_network();
    } else {
        $this->uninstall_single();
    }
}
```

`uninstall_network()` itera su tutti i blog della rete:

```php
private function uninstall_network(): void {
    $blog_ids = get_sites( [ 'fields' => 'ids' ] );

    foreach ( $blog_ids as $blog_id ) {
        switch_to_blog( $blog_id );
        $this->uninstall_single();
        restore_current_blog();
    }
}
```

Per ogni blog viene eseguita la stessa pulizia di un single-site:
- Cancellazione opzioni plugin (`ops_health_activated_at`, `ops_health_version`, `ops_health_latest_results`, `ops_health_alert_settings`, `ops_health_alert_log`)
- Rimozione cron hook (`ops_health_run_checks`)
- Cancellazione transient fissi (`ops_health_cron_check`, `ops_health_admin_notice`, `ops_health_alert_notice`)
- Cancellazione transient di cooldown dinamici via query `$wpdb` LIKE (`_transient_ops_health_alert_cooldown_%`)

## uninstall.php Fallback

`uninstall.php`

Quando l'autoloader Composer non è disponibile (ad esempio dopo un aggiornamento corrotto), `uninstall.php` ha un fallback inline con tre rami:

```
1. vendor/autoload.php esiste → usa classe Uninstaller (gestisce multisite internamente)
2. elseif is_multisite()     → fallback inline con iterazione blog
3. else                       → fallback inline single-site
```

Il fallback multisite replica lo stesso pattern di `Uninstaller::uninstall_network()`:

```php
$ops_health_blog_ids = get_sites( [ 'fields' => 'ids' ] );
foreach ( $ops_health_blog_ids as $ops_health_blog_id ) {
    switch_to_blog( $ops_health_blog_id );
    ops_health_uninstall_single_site( $wpdb );
    restore_current_blog();
}
```

Nota: le variabili nel fallback usano il prefisso `$ops_health_` per rispettare la regola WPCS `PrefixAllGlobals`.

## Testing Multisite

### Infrastruttura

`tests/bootstrap.php` supporta la variabile d'ambiente `WP_TESTS_MULTISITE`:

```php
if ( getenv( 'WP_TESTS_MULTISITE' ) ) {
    define( 'WP_TESTS_MULTISITE', true );
}
```

Quando attiva, la WordPress Test Suite carica l'ambiente come una rete multisite.

### Comandi

| Comando | Descrizione |
|---------|-------------|
| `composer test:integration:multisite` | Integration tests in modalità multisite |
| `composer test:coverage:multisite` | Coverage integration multisite (clover XML) |
| `composer test:coverage` | **3 suite**: unit + integration + multisite |

### Test Dedicati

`tests/Integration/Core/UninstallerTest.php` contiene 3 test multisite con guard:

```php
if ( ! is_multisite() ) {
    $this->markTestSkipped( 'Requires multisite.' );
}
```

I test multisite verificano:
- `uninstall_network()` itera su tutti i blog
- Le opzioni e i transient vengono rimossi per ogni blog
- `restore_current_blog()` ripristina il contesto originale

### Coverage Combinata

Il branch `is_multisite()` in `uninstall()` crea una condizione che può essere coperta al 100% solo combinando:
- **Integration single-site**: copre il ramo `else` (non multisite)
- **Integration multisite**: copre il ramo `if` (multisite)

I report clover XML sono separati:
- `coverage/clover-integration.xml` (single-site)
- `coverage/clover-multisite.xml` (multisite)

Codecov merge automaticamente i report grazie alla configurazione `carryforward: true`.
