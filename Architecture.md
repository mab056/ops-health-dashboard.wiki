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

### Rilevazione Dipendenze Circolari

Il container usa un array `$resolving` per tracciare gli abstract in fase di risoluzione. Se `make()` viene invocato per un abstract già presente in `$resolving`, viene lanciata un'eccezione:

```php
if ( isset( $this->resolving[ $abstract ] ) ) {
    throw new \Exception( "Circular dependency detected for [{$abstract}]" );
}

$this->resolving[ $abstract ] = true;

try {
    // resolve...
} finally {
    unset( $this->resolving[ $abstract ] );
}
```

Il blocco `finally` garantisce che l'array venga ripulito anche in caso di eccezione, permettendo al container di continuare a funzionare dopo un errore.

## Storage: Sentinel Object Pattern

`src/Services/Storage.php`

Il metodo `has()` usa un sentinel object per distinguere tra "la chiave esiste con valore `false`" e "la chiave non esiste":

```php
public function has( string $key ): bool {
    $sentinel = new \stdClass();
    $value    = get_option( $prefixed_key, $sentinel );
    return $sentinel !== $value;
}
```

`get_option()` restituisce il default quando la chiave è assente. Usando un `stdClass` come default, la comparazione con `!==` è sicura perché ogni `new stdClass()` è un oggetto unico.

Nota: `update_option()` è invocato con `autoload=false` per evitare che dati grandi (come i risultati dei check) vengano caricati in memoria ad ogni richiesta WordPress.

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
- `Interfaces`: contratti (`CheckInterface`, `StorageInterface`, `HttpClientInterface`, ecc.)
- `Services`: logica applicativa (scheduler, runner, storage, redaction, http client, alert manager)
- `Checks`: health checks concreti
- `Channels`: canali alert concreti
- `Admin`: menu e pagine wp-admin

## Dependency Graph (alto livello)

```
Tier 0 (foundation):
  StorageInterface, RedactionInterface

Tier 1 (infrastructure):
  HttpClientInterface  ← usato da tutti i canali outbound
  CheckInterface[]     ← 5 check concreti

Tier 2 (orchestration):
  CheckRunnerInterface ← StorageInterface, RedactionInterface, CheckInterface[]
  AlertChannelInterface[] ← StorageInterface, HttpClientInterface
  AlertManagerInterface ← StorageInterface, RedactionInterface, AlertChannelInterface[]

Tier 3 (application):
  Scheduler  ← CheckRunnerInterface, AlertManagerInterface
  Plugin     ← Menu, DashboardWidget, HealthScreen, Scheduler
```

Dipendenze dirette:
- `Plugin` → `Menu`, `DashboardWidget`, `HealthScreen`, `Scheduler`
- `Scheduler` → `CheckRunnerInterface`, `AlertManagerInterface`
- `CheckRunner` → `StorageInterface`, `RedactionInterface`, `CheckInterface[]`
- `AlertManager` → `StorageInterface`, `RedactionInterface`, `AlertChannelInterface[]`
- `Webhook/Slack/Telegram/WhatsApp` → `StorageInterface`, `HttpClientInterface`
- `Email` → `StorageInterface` (usa `wp_mail()`, non serve `HttpClientInterface`)
