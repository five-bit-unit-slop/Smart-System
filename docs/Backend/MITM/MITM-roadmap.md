# MITM - beveiligingsroadmap

> **Laatst gecontroleerd:** 2026-11-30, commit `07d4b94`.

## Architectuur

**Doel:**

```text
Pico W (WiFi) -> HTTPS + Bearer-token -> Cloudflare Worker -> Hyperdrive -> TiDB Cloud (sensordata)
                                              |
                                              +-> D1 (identiteit, sessies, gateway-credentials)
```

De Worker is de enige component met databasetoegang. Pico W, DMZ en Tkinter communiceren uitsluitend via de Worker-API.

**Tokenkeuze:** de Worker gebruikt opaque bearer-tokens in plaats van JWT. Tokens hebben 256 bits entropie en worden alleen als SHA-256-hash opgeslagen. Prefixen: `5bus_u_` voor gebruikers en `5bus_h_` voor gateways.

## Fase 1 - Worker en database

- [x] TiDB Cloud-cluster aangemaakt (gratis serverless tier).
- [x] Databaseschema gedeployed via `docs/Backend/DBs/Redesign/query.sql` (via Hyperdrive).
- [x] Cloudflare Hyperdrive-binding geconfigureerd voor productie.
- [x] `localConnectionString` ingesteld voor lokale ontwikkeling.
- [x] Worker-project opgezet met de `pg`-driver.
- [x] Endpoints getest: `/health`, `/auth/register`, `/auth/login/user`, `/auth/login/hub`, `/api/sensor-data`, `/api/get-data`.
- [x] D1-database `smart-system-identity` aangemaakt en schema gedeployed.
- [x] Legacy `/legacy/*`-routes verwijderd; ze retourneren 404.
- [ ] Legacy `users`-tabel en `gateways.owner_user_id` uit TiDB verwijderen.

## Fase 2 - Authenticatie en autorisatie

- [x] Gebruikersregistratie via `/auth/register` met feature flag, validatie en D1.
- [x] Tkinter-login: wachtwoordverificatie met scrypt en sessietoken in D1.
- [x] Gateway-registratie via `/auth/login/hub` met gebruikerssessie, D1 en TiDB.
- [x] Gateway-authenticatie via D1 `GatewayCredentials` op `/api/sensor-data`.
- [x] Sessietokenvalidatie op `/api/get-data`.
- [x] Tokenhashes in D1 en TiDB; ruwe tokens worden eenmalig teruggegeven.
- [ ] Device-registratie en device-scoped credentials voor de Pico W.
- [ ] Token refresh, intrekking en rotatie.
- [ ] Rolgebaseerde autorisatie (Admin/User).
- [ ] Meerdere gateways per gebruiker ondersteunen.

## Fase 3 - Databasebeveiliging

- [x] Hyperdrive-connection string als Cloudflare-secret via binding.
- [x] `localConnectionString` lokaal, niet in Git.
- [x] Parameterized queries via de `pg`-driver.
- [x] Deduplicatie in de Worker op `(request_id, sensor_id)`.
- [ ] Transacties voor measurement- en alert-inserts.
- [ ] `UNIQUE`-constraint in het schema afstemmen op deduplicatie per sensor.
- [ ] Least-privilege databasegebruiker: alleen INSERT en SELECT op de benodigde tabellen.
- [ ] Gateway-UUID-validatie tussen D1 en TiDB volledig afdwingen bij alle acties.
- [ ] D1 `GatewayCredentials.last_seen_at` bijwerken of verwijderen.

## Fase 4 - Netwerk en transport

- [x] TLS 1.2+ voor Cloudflare edge, Hyperdrive en TiDB.
- [ ] TLS voor Pico W naar Worker. De firmware gebruikt nu UDP naar een testserver.
- [ ] Rate limiting op `/api/sensor-data`, `/api/get-data`, `/auth/login/user`, `/auth/login/hub` en `/auth/register`.
- [ ] CORS-beleid voor de Tkinter-app.
- [ ] Security headers (HSTS, CSP, enzovoort) via Cloudflare Workers.

## Fase 5 - Datavalidatie en integriteit

- [x] Handmatige validatie van het requestenveloppe en de payloads op `/api/sensor-data`.
- [x] Validatie van `severity` en verplichte velden bij alerts.
- [x] Deduplicatie van metingen per `(request_id, sensor_id)`.
- [ ] Zod-schema-validatie voor alle inkomende payloads.
- [ ] Range checks op sensorwaarden.
- [ ] `request_id` als UUID v4 op de Pico W genereren en op de Worker valideren.
- [ ] Idempotente afhandeling van alle insertpaden, inclusief transacties.

## Fase 6 - Observability en veerkracht

- [x] `/health` controleert D1 en TiDB daadwerkelijk en retourneert 200 of 500.
- [x] Observability aangezet in `wrangler.jsonc`.
- [ ] Structured logging (JSON) naar Cloudflare Logs.
- [ ] Metrics: requestlatentie, error rate en databasepoolgebruik.
- [ ] Alerting op error rate en latency.
- [ ] Integratietest: Pico W -> Worker -> Hyperdrive -> TiDB.
- [x] TiDB PostgreSQL-compatibiliteit gevalideerd (public preview). Connectiviteit en queryuitvoering zijn geverifieerd.

## Implementatievolgorde

1. Worker en database: voltooid.
2. Authenticatie en autorisatie: grotendeels voltooid, device-credentials ontbreken.
3. Databasebeveiliging: gedeeltelijk voltooid.
4. Netwerk en transport: gedeeltelijk voltooid.
5. Datavalidatie en integriteit: gedeeltelijk voltooid.
6. Observability en veerkracht: gedeeltelijk voltooid.

## Huidige mijlpaal

De Worker kan gebruikers registreren, gebruikers en gateways laten inloggen, metingen en alerts opslaan en data teruggeven aan de Tkinter-app. De volgende stap is device- en sensor-onboarding, zodat de Pico W met een eigen credential via HTTPS kan publiceren. Daarna volgen transacties, rate limiting en structured logging.

## Notities

- **Zero out-of-pocket cost:** TiDB Cloud Serverless free tier, Cloudflare Workers free tier, Hyperdrive free tier en D1 free tier.
- **TiDB PostgreSQL-compatibiliteit is public preview.** Connectiviteit en queryuitvoering zijn geverifieerd via de gedeployde Worker.
- **Back-ups:** TiDB Cloud Starter maakt dagelijkse snapshots. Point-in-time recovery is op deze tier niet beschikbaar. Zie `docs/security/infrastructure-plan.md`.
- **D1 is de bron van waarheid voor identiteit.** TiDB bevat in het doelschema geen gebruikers.
- **Azure wordt niet actief gebruikt.** De Azure-DB-Bridge is legacy en hoort niet bij de actieve architectuur.
- De D1-tabel `processed_requests` is verouderd. Deduplicatie gebeurt in de Worker op `(request_id, sensor_id)`.
