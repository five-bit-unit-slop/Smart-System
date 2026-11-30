# Documentatie

Deze map bevat de documentatie voor het Smart-System-project.

> **Deze repository bevat alleen documentatie.** De implementatie staat in de repositories `MITM-server`, `DMZ`, `PICO` en `TKinter-application`. `Azure-DB-Bridge` is legacy en hoort niet bij de actieve architectuur.

## Structuur

```text
docs/
|-- Backend/
|   |-- DBs/
|   |   |-- Redesign/       # Doelschema voor TiDB (bron van waarheid)
|   |   |   |-- SQLdb.md    # Databasedesign en cross-database-relaties
|   |   |   `-- query.sql   # DDL en migratiestappen
|   |   |-- TiDB/           # Verouderd TiDB-schema, alleen referentie
|   |   |-- Azure/          # Verouderd Azure SQL-schema, alleen referentie
|   |   `-- D1/             # Actief identiteitsschema (smart-system-identity)
|   |       |-- 0001_initial.sql          # Verouderd: processed_requests
|   |       |-- 0002_identity_schema.sql  # Users, UserSessions, GatewayCredentials
|   |       `-- README.md
|   |-- MITM/
|   |   |-- MITM.md         # MITM-serverontwerp en huidige status
|   |   `-- MITM-roadmap.md # Beveiligingsroadmap
|   `-- DMZ.md              # Raspberry Pi-fallbackgateway
|-- Frontend/
|   `-- Tkinter.md          # Desktopapplicatie, thema's en bekende problemen
|-- security/
|   |-- threat-model.md     # Dreigingsmodel
|   `-- infrastructure-plan.md # Hosting, back-ups, beschikbaarheid en herstel
|-- TI/
|   |-- modules.md          # Hardwaremodules
|   |-- pico-firmware.md    # Pico W-firmware en protocollen (UDP, MQTT, BLE)
|   `-- webtest.md          # JSON-protocolvoorbeelden uit de eerste LAN-test
|-- Brand guidelines/       # Logo's en kleurenpalet
`-- bim/                    # Stakeholderanalyse
```

## Architectuurbeslissingen

- **Sensordata:** TiDB Cloud (PostgreSQL-compatibel, public preview) via Cloudflare Hyperdrive.
- **Identiteit en toegang:** Cloudflare D1 (`smart-system-identity`) voor gebruikers, sessies en gateway-credentials.
- **Connection pooling:** Cloudflare Hyperdrive.
- **Backend:** Cloudflare Worker (Node.js HTTP-compat) met de `pg`-driver.
- **Dataflow:** Pico W -> Worker -> Hyperdrive -> TiDB voor sensordata. Tkinter -> Worker -> D1 voor login en sessies.
- **Authenticatie:** opaque bearer-tokens, geen JWT. Prefix `5bus_u_` voor gebruikers, `5bus_h_` voor gateways. Alleen SHA-256-hashes worden opgeslagen.
- **Kosten:** gratis tiers voor Cloudflare Workers, Hyperdrive, TiDB Cloud Serverless en D1.
- **Schema:** doelschema in `docs/Backend/DBs/Redesign/`. Oude TiDB- en Azure-schemas zijn verouderd.
- **Cross-database-relaties:** D1 en TiDB zijn aparte databases. Gateway-UUID's worden door de Worker gevalideerd. Er is geen SQL foreign key tussen beide databases.

## Geverifieerde implementatiestatus

De stand is op **2026-11-30** gecontroleerd tegen de repositories. De Worker-status hieronder komt uit de code en eerdere deploymentcontroles; er is niet opnieuw rechtstreeks tegen de Cloudflare- of TiDB-omgeving getest.

De volgende onderdelen zijn gedeployed of lokaal werkend:

- **Cloudflare Worker** (`MITM-server`): gedeployed met de Node.js HTTP-compatibiliteitslaag (`httpServerHandler`).
- **Worker-endpoints:**
  - `GET /health` -> controleert D1 en TiDB en retourneert 200 of 500.
  - `POST /auth/register` -> geimplementeerd: feature flag, validatie, unieke gebruikersnaam en scrypt-hash in D1.
  - `POST /auth/login/user` -> geimplementeerd: D1-lookup, scrypt-verificatie en sessietoken van een uur.
  - `POST /auth/login/hub` -> geimplementeerd: gebruikerssessie valideren, gateway in D1 en TiDB aanmaken met rollback.
  - `POST /api/sensor-data` -> geimplementeerd: hubtoken valideren, metingen en alerts opslaan, dedupliceren op `(request_id, sensor_id)` en `last_seen_at` bijwerken.
  - `POST /api/get-data` -> geimplementeerd: gebruikerstoken valideren en metingen of alerts van de eigen gateway lezen.
  - `GET /auth` -> 404 met een verwijzing naar de auth-routes.
  - `/legacy/*` -> 404.
- **`pg`-driver:** geintegreerd en voert queries uit via Hyperdrive.
- **Hyperdrive-binding:** geconfigureerd in productie. Lokaal wordt `localConnectionString` gebruikt.
- **TiDB Cloud:** database `postgres`, PostgreSQL-compatibiliteit 17.0. Tabellen `gateways`, `devices`, `sensors`, `measurements`, `alerts` en de legacy tabel `users`.
- **D1:** binding `smart_system_identity` is actief. Tabellen `Users`, `UserSessions` en `GatewayCredentials`.
- **Pico W:** WiFi, LDR, draaiknop en UDP naar `192.168.137.1:8080`. Daarnaast MQTT- en BLE-experimenten.
- **DMZ:** Flask met `POST /sensor` en `GET /health` op poort 5000.
- **Tkinter:** lokale login met PBKDF2, dashboard, simulateknoppen en gebeurtenissenlogboek. De applicatie gebruikt de Worker-API nog niet.

**Nog niet geimplementeerd of niet geverifieerd:**

- Device- en sensor-onboarding in TiDB.
- Device-scoped credentials voor de Pico W.
- HTTPS van Pico W naar de Worker.
- DMZ-buffering en forwarding naar de Worker.
- Tkinter-koppeling met de Worker-API.
- Transacties voor measurement- en alert-inserts.
- Rate limiting, Zod-validatie en structured logging.
- Token refresh, intrekking en rotatie.
- Verwijderen van de legacy `users`-tabel en `gateways.owner_user_id` uit TiDB.
- Scrypt-benchmark binnen de Workers CPU- en geheugenlimieten.

Zie de README van de repository en `CSC-progress.md` voor het volledige overzicht.
