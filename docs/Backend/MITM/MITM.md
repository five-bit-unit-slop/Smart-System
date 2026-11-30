# MITM-serverontwerp

> **Implementatie staat in een aparte repository:** `MITM-server`. Dit document beschrijft het ontwerp en de huidige implementatiestatus.
>
> **Laatst gecontroleerd:** 2026-11-30, commit `07d4b94`.

## Gegevensstroom

**Doelarchitectuur:**

```text
Pico W (WiFi) -> HTTPS + Bearer-token -> Cloudflare Worker -> Hyperdrive -> TiDB Cloud (sensordata)
                                              |
                                              +-> D1 (identiteit, sessies, gateway-credentials)

Tkinter-app -> HTTPS + gebruikerstoken -> Cloudflare Worker
DMZ (Raspberry Pi) -> HTTPS + hubtoken -> Cloudflare Worker
```

**Huidige implementatie:**

```text
Pico W -> UDP (lokaal LAN) -> 192.168.137.1:8080 (testserver)
Cloudflare Worker -> Hyperdrive -> TiDB Cloud (insert measurements/alerts, read endpoints)
Cloudflare Worker -> D1 (registratie, login, sessies, gateway-credentials)
Tkinter -> lokaal (geen API-koppeling)
DMZ Flask -> /sensor en /health (geen buffering, geen forwarding)
```

De Worker is de enige component met databasetoegang. Pico W, DMZ en Tkinter hebben geen databasecredentials.

## Technisch ontwerp

- Cloudflare Worker met Node.js HTTP-compatibiliteit (`httpServerHandler`).
- JavaScript en TypeScript gemengd.
- Database driver: `pg` (node-postgres) voor TiDB via Hyperdrive.
- Connection pooling: Cloudflare Hyperdrive, binding `HYPERDRIVE`.
- Database: TiDB Cloud (PostgreSQL-compatibel, public preview). Connectiviteit is geverifieerd.
- Identiteitsdatabase: Cloudflare D1 `smart-system-identity`, binding `smart_system_identity`.
- KV: binding `SETTINGS` met feature flags `allow_login`, `allow_registration`, `allow_sensor_receiving` en `allow_sensor_reading`. Alleen de waarde `true` schakelt een functie in.
- Statische bestanden: map `public/` wordt als Worker-asset geserveerd.
- Observability staat aan in `wrangler.jsonc`, maar de code gebruikt nog `console.log`/`console.error` in plaats van structured logging.

## Endpoints

| Endpoint | Methode | Status |
|----------|---------|--------|
| `/health` | GET | Controleert D1 (`SELECT 1`) en TiDB via Hyperdrive (`SELECT 1`). Retourneert `{"status":"ok","hyperdrive":200}` of HTTP 500. |
| `/auth/register` | POST | Geimplementeerd. Maakt een gebruiker in D1 na de `allow_registration`-check. |
| `/auth/login/user` | POST | Geimplementeerd. Verifieert het wachtwoord en maakt een sessietoken in D1. |
| `/auth/login/hub` | POST | Geimplementeerd. Valideert een gebruikerssessie en maakt een gateway in D1 en TiDB. |
| `/auth` | ANY | Retourneert 404 met een verwijzing naar de drie auth-routes. |
| `/api/sensor-data` | POST | Geimplementeerd. Valideert een hubtoken en slaat metingen of alerts op in TiDB. |
| `/api/get-data` | POST | Geimplementeerd. Leest metingen of alerts voor de gateway van de ingelogde gebruiker. |
| `/legacy/*` | ANY | Retourneert 404. Verouderde routes zijn verwijderd. |
| overig | ANY | Retourneert 404. |

## Authenticatie

De Worker gebruikt **opaque bearer-tokens**, geen JWT. Deze keuze vervangt het eerdere JWT-plan: tokens hebben 256 bits entropie, worden eenmalig aan de client teruggegeven en alleen als SHA-256-hash opgeslagen.

| Client | Token | Prefix | Opslag |
|--------|-------|--------|--------|
| Tkinter-gebruiker | Sessietoken, 1 uur geldig | `5bus_u_` | `UserSessions.token_hash` in D1 |
| DMZ-gateway | Langlevend hubtoken | `5bus_h_` | `GatewayCredentials.token_hash` in D1 en `gateways.hash` in TiDB |
| Pico W | Nog geen werkend token | - | - |

- Een token bestaat uit de prefix plus 64 hex-tekens (32 random bytes).
- `loginValidation` controleert het token in D1, inclusief `is_revoked`, `is_active` en `expires_at`.
- Verlopen gebruikerssessies worden bij de eerstvolgende controle op `is_revoked = 1` gezet.
- Er is nog geen endpoint voor token refresh of expliciete intrekking.
- De Pico W stuurt nog een token in de JSON-payload via UDP. De Worker leest dat veld niet; `/api/sensor-data` vereist de `Authorization`-header.

### Registratie

1. Lees `allow_registration` uit KV. Alleen `true` staat registratie toe; anders HTTP 423.
2. Valideer dat `username` en `password` strings zijn, niet leeg en maximaal 255 tekens.
3. Weiger een bestaande gebruikersnaam met HTTP 409.
4. Hash het wachtwoord met scrypt en sla de gebruiker op in D1.
5. Retourneer het nieuwe `user_id`.

### Login gebruiker

1. Lees `allow_login` uit KV.
2. Valideer de JSON-body.
3. Zoek de gebruiker op in `Users`. Onbekende of inactieve accounts krijgen dezelfde melding: `Credentials invalid.`
4. Verifieer het wachtwoord met scrypt.
5. Maak een token `5bus_u_<64 hex>`, hash het met SHA-256 en sla de hash op in `UserSessions` met een vervaltijd van een uur.
6. Retourneer het ruwe token eenmalig.

### Login hub (gateway)

1. Lees `allow_login` uit KV.
2. Vereist `Authorization: Bearer 5bus_u_<64 hex>` en valideert de gebruikerssessie in D1.
3. Genereert een `gateway_id` (UUID) en een hubtoken `5bus_h_<64 hex>`.
4. Slaat de tokenhash op in D1 `GatewayCredentials`.
5. Maakt een rij in TiDB `gateways` met dezelfde UUID en tokenhash.
6. Verwijdert de D1-credentials weer als de TiDB-insert mislukt.
7. Retourneert `gateway_id` en het ruwe hubtoken.

### Wachtwoordopslag

De Worker gebruikt `@better-auth/utils/password`. Op Workers gebruikt die bibliotheek `node:crypto.scrypt` met `N=16384`, `r=16`, `p=1` en `dkLen=64`. Het opslagformaat is `<salt-hex>:<key-hex>`.

Argon2id is op Cloudflare Workers mogelijk via WebAssembly, bijvoorbeeld met `hash-wasm`. De huidige code gebruikt desondanks scrypt, omdat het native beschikbaar is en geen WASM-laag nodig heeft. De CPU- en geheugenkosten moeten nog worden gemeten binnen de Workers-limieten.

## Sensor-data verwerken

`POST /api/sensor-data` doorloopt deze stappen:

1. Lees `allow_sensor_receiving` uit KV.
2. Vereist `Authorization: Bearer 5bus_h_<64 hex>` en valideert het hubtoken in D1.
3. Parse de JSON-body en controleer het enveloppe: `version` moet `1.0` zijn, `action` moet `sensor.measurement` of `sensor.alert` zijn, en `request_id`, `timestamp`, `device.id` en een niet-lege `payloads` zijn verplicht.
4. Controleert dat de gateway actief is in TiDB.
5. Zoekt het device op naam binnen de gateway. Onbekende devices geven HTTP 404.
6. Werkt `last_seen_at` bij voor de gateway en het device in TiDB.
7. Bij `sensor.measurement`: zoekt elke sensor op naam binnen het device, controleert de eenheid en slaat de meting op. Duplicaten worden overgeslagen op basis van `(request_id, sensor_id)`.
8. Bij `sensor.alert`: valideert `alert_type` en `severity` (`info`, `warning`, `critical`), zoekt optioneel de sensor en slaat de alert op.
9. Retourneert het aantal ontvangen metingen of alerts en het aantal overgeslagen duplicaten.

`POST /api/get-data` doorloopt deze stappen:

1. Lees `allow_sensor_reading` uit KV.
2. Vereist `Authorization: Bearer 5bus_u_<64 hex>` en valideert de gebruikerssessie.
3. Zoekt de eerste actieve gateway van de gebruiker in D1 `GatewayCredentials`.
4. Controleert de gateway en het device in TiDB en leest metingen of alerts, met `limit` tussen 1 en 100 (standaard 50).

## Databaseoperaties

- Alle queries via de `pg`-driver met parameterized statements.
- Metingen en alerts worden per rij geinsert. Er is nog geen expliciete transactie: bij een fout halverwege blijven eerdere rijen staan.
- Deduplicatie is geimplementeerd in de Worker met een `SELECT` op `(request_id, sensor_id)` voorafgaand aan de insert.
- **Schema-aandachtspunt:** het gedocumenteerde doelschema heeft `UNIQUE` op `measurements.request_id`, terwijl de Worker per sensor dedupliceert. Een request met meerdere sensoren botst daardoor met die constraint. Het schema en de Worker moeten op elkaar worden afgestemd, bijvoorbeeld `UNIQUE(request_id, sensor_id)`.
- Connection pooling via Hyperdrive in productie. Lokaal wordt `localConnectionString` gebruikt.
- Device- en sensorrijen moeten al in TiDB bestaan. Er is nog geen onboarding-endpoint dat ze aanmaakt.

## Beveiliging

- De Worker heeft als enige component databasetoegang.
- Tokens worden gehasht opgeslagen en zijn niet uit de database te herstellen.
- Wachtwoorden worden met scrypt gehasht. De verificatie gebeurt via `@better-auth/utils`; timing-safe vergelijking is nog niet apart geverifieerd.
- Invoervalidatie is handmatig. Zod-schema's of een equivalent zijn nog niet geimplementeerd.
- Rate limiting op `/api/sensor-data`, `/api/get-data`, `/auth/login/user`, `/auth/login/hub` en `/auth/register` ontbreekt.
- Structured logging en metrics ontbreken; `console.log` en `console.error` worden gebruikt.
- TLS is actief voor Cloudflare edge, Hyperdrive en TiDB. Pico W naar Worker gebruikt nog UDP zonder TLS.
- CORS-beleid en security headers (HSTS, CSP) zijn nog niet ingesteld.
- Het hubtoken is langlevend en er is nog geen rotatie- of intrekkingsflow.

## Geverifieerde resultaten

- `GET /health` controleert D1 en TiDB en retourneert HTTP 200 bij succes.
- `POST /auth/register`, `POST /auth/login/user` en `POST /auth/login/hub` zijn geimplementeerd en gebruiken D1.
- `POST /api/sensor-data` slaat metingen en alerts op in TiDB en werkt `last_seen_at` bij.
- `POST /api/get-data` leest metingen en alerts voor de gateway van de gebruiker.
- De TiDB-database rapporteert database `postgres` en PostgreSQL-compatibiliteit 17.0.
- De D1-database bevat `Users`, `UserSessions` en `GatewayCredentials`.
- De TiDB-database bevat `gateways`, `devices`, `sensors`, `measurements`, `alerts` en de legacy tabel `users`.

## Openstaande punten

- Device- en sensor-onboarding: endpoints om devices en sensors in TiDB aan te maken.
- Device-scoped credentials voor de Pico W, zodat `/api/sensor-data` niet alleen van een hubtoken afhankelijk is.
- HTTPS-client en tokenafhandeling op de Pico W.
- Transacties voor measurement- en alert-inserts.
- `request_id` en `UNIQUE`-constraint op elkaar afstemmen.
- Rate limiting, Zod-validatie en structured logging toevoegen.
- Token refresh, intrekking en rotatie implementeren.
- D1 `GatewayCredentials.last_seen_at` bijwerken of verwijderen; die kolom wordt nu niet gebruikt.
- Legacy `users` en `gateways.owner_user_id` uit TiDB verwijderen.
- Scrypt benchmarken binnen de Workers CPU- en geheugenlimieten.
- Meerdere gateways per gebruiker ondersteunen; `/api/get-data` pakt nu de eerste actieve gateway.
