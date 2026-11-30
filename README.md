# Slim beveiligingssysteem voor woningen

## Over deze repository

Deze repository bevat de documentatie voor de ontwikkeling van een slim beveiligingssysteem voor woningen.

Het systeem is ontworpen om ongewenste toegang te detecteren, een alarm te activeren en gebruikers te waarschuwen bij verdachte activiteiten. Hardware en software worden gecombineerd tot een beveiligingsoplossing.

**Laatst gecontroleerd:** 2026-11-30.

## Projectstructuur

```text
Smart-System/              # Documentatie (deze repository)
|-- docs/                  # Technische documentatie, beveiliging, branding

MITM-server/               # Cloudflare Worker (MITM API)
DMZ/                       # Flask-gateway op Raspberry Pi
PICO/                      # MicroPython-firmware voor Pico W
TKinter-application/       # Desktopapplicatie
Azure-DB-Bridge/           # Legacy, niet actief
.github/                   # Organisatieprofiel en statistiekengenerator
```

De implementatierepositories staan naast deze repository. Deze repository bevat alleen documentatie.

## Functionaliteiten

- **Bewegingsdetectie:** detecteren van beweging met PIR, laser en LDR.
- **Toegangscontrole:** gebruikers identificeren via login in de Tkinter-applicatie.
- **Alarmsysteem:** hoorbaar en zichtbaar alarm activeren bij ongeautoriseerde toegang (simulatie in het prototype).
- **Bedieningsdashboard:** het beveiligingssysteem in- en uitschakelen via de Tkinter-applicatie.
- **Gebeurtenissenlogboek:** gebeurtenissen lokaal opslaan in de Tkinter-app en metingen en alerts opslaan in TiDB Cloud.
- **Data-API:** metingen en alerts teruglezen via de Worker.

## Technische onderdelen

| Onderdeel | Technologie | Status |
|---|---|---|
| **Sensoren (Pico W)** | Raspberry Pi Pico W, HC-SR501 PIR, HW-493 laser, LDR, draaiknop | Prototype: UDP naar een lokaal test-IP. MQTT- en BLE-experimenten aanwezig. |
| **Lokale gateway (DMZ)** | Raspberry Pi, Flask | `/sensor` POST en `/health` GET op poort 5000. Geen buffering, geen forwarding. |
| **MITM API** | Cloudflare Worker, Node.js HTTP-compat, `pg` | Gedeployed. Registratie, login, gateway-registratie, sensorinsert en dataread geimplementeerd. |
| **Database (sensordata)** | TiDB Cloud (PostgreSQL-compatibel, public preview) | 5 doeltabellen gedeployed, plus legacy `users`. |
| **Database (identiteit)** | Cloudflare D1 (`smart-system-identity`) | Actief. Users, UserSessions en GatewayCredentials gedeployed. |
| **Connection pooling** | Cloudflare Hyperdrive | Binding geconfigureerd en getest. |
| **Desktopapplicatie** | Python, Tkinter, Azure-thema | Login met PBKDF2, dashboard, simulatie en logboek. Geen API-koppeling. Op dit moment een syntaxfout in `main.py`. |
| **Organisatieprofiel** | GitHub Actions, Python | Genereert elke 6 uur statistieken voor het org-profiel. |

**Doelarchitectuur:** Pico W -> HTTPS + Bearer-token -> Cloudflare Worker -> Hyperdrive -> TiDB Cloud. D1 beheert identiteit, sessies en gateway-credentials.

**Huidige realiteit:** Pico W -> UDP -> lokaal test-IP. Worker -> Hyperdrive -> TiDB werkt voor insert en read. Worker -> D1 werkt voor registratie, login, sessies en gateway-authenticatie. Tkinter heeft geen API-koppeling. DMZ buffert en forwardt niet.

## Architectuur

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
Cloudflare Worker -> Hyperdrive -> TiDB Cloud (insert en read)
Cloudflare Worker -> D1 (registratie, login, sessies, gateway-credentials)
Tkinter -> lokaal (geen API)
DMZ Flask -> /sensor en /health (geen buffering, geen forwarding)
```

De lokale Raspberry Pi is bedoeld als fallback-gateway voor alarm en buffering, maar die functionaliteit is nog niet geimplementeerd.

## Authenticatie

De Worker gebruikt **opaque bearer-tokens**, geen JWT:

- `5bus_u_<64 hex>` voor gebruikerssessies, een uur geldig.
- `5bus_h_<64 hex>` voor gateways, langlevend.
- Tokens hebben 256 bits entropie en worden alleen als SHA-256-hash opgeslagen.
- Wachtwoorden worden met scrypt gehasht via `@better-auth/utils`.
- De Pico W stuurt nog een token in de JSON-payload via UDP. De Worker leest dat veld niet.

## Geimplementeerde en bekende functionaliteit

**Cloudflare Worker (`MITM-server`, gedeployed):**

- `GET /health` -> controleert D1 (`SELECT 1`) en TiDB via Hyperdrive (`SELECT 1`). Retourneert 200 of 500.
- `POST /auth/register` -> geimplementeerd. Feature flag, validatie, unieke gebruikersnaam en scrypt-hash in D1.
- `POST /auth/login/user` -> geimplementeerd. D1-lookup, scrypt-verificatie en sessietoken van een uur.
- `POST /auth/login/hub` -> geimplementeerd. Gebruikerssessie valideren en gateway in D1 en TiDB aanmaken met rollback.
- `POST /api/sensor-data` -> geimplementeerd. Hubtoken valideren, metingen en alerts opslaan, duplicaten overslaan en `last_seen_at` bijwerken.
- `POST /api/get-data` -> geimplementeerd. Gebruikerstoken valideren en metingen of alerts van de eigen gateway lezen.
- `GET /auth` -> 404 met een verwijzing naar de auth-routes.
- `/legacy/*` -> 404.
- `pg`-driver en Hyperdrive-binding werken.
- D1-binding `smart_system_identity` is actief.
- TiDB-connectiviteit: database `postgres`, PostgreSQL-compatibiliteit 17.0.

**DMZ Flask (`DMZ`, lokaal):**

- `POST /sensor` -> ontvangt JSON, print de payload en retourneert 200. Ongeldige JSON geeft 400.
- `GET /health` -> retourneert `{"status":"online"}`.
- Draait op `0.0.0.0:5000`.

**Pico W (`PICO`, MicroPython):**

- WiFi-verbinding werkt.
- ADC-lezingen voor LDR en draaiknop.
- UDP-verzending naar `192.168.137.1:8080` met een lokale testserver.
- `request_id` gebruikt `utime.ticks_ms()`, geen UUID v4.
- Geen HTTPS en geen door de Worker geaccepteerd token.
- MQTT-experiment voor de HC-SR501 PIR-sensor, met TLS op poort 8883.
- `aioble`-BLE-bibliotheek aanwezig; nog geen BLE-firmware-entrypoint.
- WiFi-gegevens staan in Git; MQTT-instellingen zijn placeholders. De WiFi-gegevens moeten worden verwijderd en geroteerd.

**Tkinter (`TKinter-application`):**

- Login met PBKDF2-HMAC-SHA256 (600.000 iteraties, 16-byte salt) op basis van `data.json`.
- Dashboard met systeem actief/inactief-toggle, datum en tijd.
- Simulatie: deur, achterdeur, achterraam en garagedeur.
- Alarmsimulatie.
- Gebeurtenissenlogboek in `logboek.json`, met een venster om het logboek te bekijken.
- Azure light-thema; het dark-thema wordt meegeleverd.
- Geen API-koppeling naar de Worker.
- Op commit `e6c6561` start de app niet door een `IndentationError` en een ontbrekende `datetime`-import. Zie `docs/Frontend/Tkinter.md`.

**Nog niet geimplementeerd:**

- Device- en sensor-onboarding in TiDB.
- Device-scoped credentials voor de Pico W.
- HTTPS van Pico W naar de Worker.
- DMZ: SQLite-buffering, forwarding naar de Worker en `/alarm`.
- Tkinter: echte API-calls.
- Transacties voor measurement- en alert-inserts.
- Rate limiting, Zod-validatie en structured logging.
- Token refresh, intrekking en rotatie.
- Verwijderen van de legacy `users`-tabel en `gateways.owner_user_id` uit TiDB.

## Datamodellen

### TiDB Cloud (sensordata)

Zie `docs/Backend/DBs/Redesign/SQLdb.md` voor het volledige doelschema.

| Tabel | Doel | Status |
|-------|------|--------|
| `gateways` | Raspberry Pi-gateways | **Gedeployed en gebruikt** |
| `devices` | Pico W-sensorknopen | **Gedeployed, nog geen onboarding** |
| `sensors` | Sensoren per device | **Gedeployed, nog geen onboarding** |
| `measurements` | Historische meetwaarden, `request_id` | **Gedeployed en gebruikt** |
| `alerts` | Beveiligingsgebeurtenissen | **Gedeployed en gebruikt** |

De Worker dedupliceert metingen op `(request_id, sensor_id)`. Het gedocumenteerde schema heeft nog `UNIQUE` op alleen `request_id`; dat botst met een request dat meerdere sensoren bevat. Dit moet nog worden aangepast.

De huidige TiDB-database bevat daarnaast nog een legacy `users`-tabel en `gateways.owner_user_id`. Die horen niet in het doelschema en worden verwijderd zodra de migratie is uitgevoerd.

### Cloudflare D1 (identiteit)

Zie `docs/Backend/DBs/D1/README.md`.

| Tabel | Doel |
|-------|------|
| `Users` | Gebruikersaccounts en wachtwoordhashes |
| `UserSessions` | Sessietokens met vervaltijd en intrekking |
| `GatewayCredentials` | Gatewaytokens en eigenaar |

D1 is de bron van waarheid voor identiteit. TiDB bevat in het doelschema geen gebruikers. De koppeling tussen beide databases verloopt via gedeelde UUID's en wordt door de Worker gevalideerd. Er is geen SQL foreign key tussen D1 en TiDB.

De oude schema's in `docs/Backend/DBs/TiDB/` en `docs/Backend/DBs/Azure/` zijn verouderd en blijven alleen als referentie staan.

## Beveiliging (doel versus huidig)

| Aspect | Doel | Huidig |
|--------|------|--------|
| Architectuur | Zero Trust | Deels: Worker heeft als enige databasetoegang. |
| Transport | TLS overal | Worker naar TiDB via Hyperdrive: ja. Pico W naar Worker: nee, UDP. DMZ: lokaal zonder TLS. |
| Auth Pico W naar Worker | Device-scoped credential | Token in JSON-payload via UDP; Worker leest dit niet. |
| Auth DMZ naar Worker | Hubtoken | Worker kan hubtokens valideren; DMZ forwardt nog niet. |
| Auth Tkinter naar Worker | Login en gebruikerstoken | Login, sessies en dataread geimplementeerd. Tkinter gebruikt de API nog niet. |
| Worker naar TiDB | Hyperdrive-binding | Geimplementeerd. |
| Worker naar D1 | D1-binding | Geimplementeerd voor registratie, login, sessies en gateway-authenticatie. |
| Geheimen in Git | Nooit | Hyperdrive-binding en `localConnectionString` lokaal. **Pico-repository bevat echte WiFi-gegevens.** |
| Wachtwoorden | Sterke, langzame hash | Tkinter: PBKDF2. Worker: scrypt via `@better-auth/utils`. Benchmark nog open. |
| Tokens | Hashed opslaan, kunnen intrekken | SHA-256-hashes in D1 en TiDB. Geen refresh of rotatie. |
| Invoervalidatie | Zod-schema's op alle endpoints | Handmatige validatie in auth- en dataroutes. |
| Duplicaatbescherming | Unieke `request_id` | Worker dedupliceert op `(request_id, sensor_id)`; schema-constraint nog niet aangepast. |
| Rate limiting | Op alle publieke endpoints | Nog niet geimplementeerd. |
| DB-credentials | Alleen Worker via Hyperdrive en D1 | Geimplementeerd. |

Zie `docs/security/threat-model.md` en `docs/security/infrastructure-plan.md` voor details.

## Huidige status per repository

**`MITM-server` (MITM API, gedeployed):**

- [x] Worker gedeployed op Cloudflare Workers.
- [x] `pg`-driver en Hyperdrive-binding werken.
- [x] `GET /health` controleert D1 en TiDB en retourneert 200 of 500.
- [x] `POST /auth/register` met feature flag, validatie en D1.
- [x] `POST /auth/login/user` met D1 en scrypt.
- [x] `POST /auth/login/hub` met gebruikerssessie, D1 en TiDB.
- [x] `POST /api/sensor-data` met hubtoken, insert en deduplicatie.
- [x] `POST /api/get-data` met gebruikerstoken en read.
- [x] `/legacy/*` retourneert 404.
- [ ] Device- en sensor-onboarding.
- [ ] Transacties voor measurement- en alert-inserts.
- [ ] Rate limiting.
- [ ] Zod-validatie.
- [ ] Structured logging.
- [ ] Token refresh, intrekking en rotatie.
- [ ] Legacy `users` en `gateways.owner_user_id` uit TiDB verwijderen.

**`DMZ` (Flask op Raspberry Pi, lokaal):**

- [x] `POST /sensor` -> ontvangt JSON, print, 200.
- [x] `GET /health` -> 200.
- [ ] SQLite-buffering (`measurements_queue`).
- [ ] Forwarding naar de Worker.
- [ ] `POST /alarm`.
- [ ] `systemd`-serviceconfiguratie.
- [ ] Pico W-authenticatie.

**`PICO` (MicroPython):**

- [x] WiFi-verbinding.
- [x] ADC-lezingen voor LDR en draaiknop.
- [x] UDP-verzending naar een hardcoded IP en poort.
- [x] MQTT-drivers en PIR-experiment.
- [x] `aioble`-BLE-bibliotheek en host-side BLE-scan.
- [ ] HTTPS naar het Worker-endpoint.
- [ ] Device-token dat de Worker accepteert.
- [ ] UUID v4 `request_id`.
- [ ] Offline queue en retry-logica.
- [ ] BLE-firmware.
- [ ] WiFi-geheimen uit Git verwijderen en roteren; MQTT-configuratie via een voorbeeldbestand.

**`TKinter-application` (desktop):**

- [x] PBKDF2-HMAC-SHA256-login (600.000 iteraties, 16-byte salt).
- [x] Azure light-thema, dark-thema meegeleverd.
- [x] Dashboard met actief/inactief-toggle, datum en tijd.
- [x] Simulatie van deur, achterdeur, achterraam, garagedeur en alarm.
- [x] Gebeurtenissenlogboek en logboekvenster.
- [ ] Syntax- en importfouten oplossen.
- [ ] API-koppeling naar de Worker.
- [ ] Alertweergave.
- [ ] Multi-userondersteuning.
- [ ] Configuratie via omgevingsvariabelen of configbestand.

**Database:**

- [x] TiDB-doelschema gedefinieerd: `gateways`, `devices`, `sensors`, `measurements`, `alerts`.
- [x] TiDB-schema gedeployed. De database bevat nog een legacy `users`-tabel.
- [x] D1-identiteitsschema gedefinieerd en gedeployed.
- [ ] `UNIQUE`-constraint op `measurements` afstemmen op deduplicatie per sensor.
- [ ] Legacy `users` en `gateways.owner_user_id` uit TiDB verwijderen.

## Openstaande punten

- Pico W naar Worker: HTTPS en device-credentials implementeren. Nu UDP met een token in de payload.
- Device- en sensor-onboarding bouwen.
- DMZ naar Pico W: lokaal protocol kiezen (HTTP, MQTT of BLE).
- Netwerkuitval: DMZ SQLite-buffering en Pico W offline queue.
- Toegangscontrolehardware (RFID, keypad of pincode) op de DMZ.
- Alarmhardware (buzzer, LED) op de DMZ.
- Monitoring en alerting voor uptime, healthchecks en Hyperdrive-pool.
- Rate limiting, Zod-validatie en structured logging.
- Token refresh, intrekking en rotatie.
- Geheimen uit de Pico-repository verwijderen en roteren.
- Legacy-identiteit uit TiDB verwijderen.
- Scrypt benchmarken binnen de Workers CPU- en geheugenlimieten.
- Beslissen of Argon2id via WASM nodig is op basis van de benchmark.

## Documentatieoverzicht

| Bestand | Onderwerp |
|---|---|
| `docs/README.md` | Documentatie-index |
| `docs/Backend/DBs/Redesign/SQLdb.md` | Doelschema voor TiDB en cross-database-relaties |
| `docs/Backend/DBs/Redesign/query.sql` | DDL voor het doelschema en migratiestappen |
| `docs/Backend/DBs/D1/README.md` | D1-identiteitsschema |
| `docs/Backend/DBs/TiDB/SQLdb.md` | Verouderd TiDB-schema, alleen referentie |
| `docs/Backend/DBs/Azure/SQLdb.md` | Verouderd Azure SQL-schema, alleen referentie |
| `docs/Backend/MITM/MITM.md` | MITM-serverontwerp en huidige status |
| `docs/Backend/MITM/MITM-roadmap.md` | Beveiligingsroadmap |
| `docs/Backend/DMZ.md` | Raspberry Pi-gatewayontwerp |
| `docs/Frontend/Tkinter.md` | Desktopapplicatie, thema's en bekende problemen |
| `docs/security/threat-model.md` | Dreigingsmodel |
| `docs/security/infrastructure-plan.md` | Hosting, back-ups, beschikbaarheid en herstel |
| `docs/TI/modules.md` | Hardwaremodules |
| `docs/TI/pico-firmware.md` | Pico W-firmware en protocollen |
| `docs/TI/webtest.md` | JSON-protocolvoorbeelden uit de eerste LAN-test |
| `docs/Brand guidelines/` | Logo's en kleurenpalet |
| `docs/bim/Stakeholderanalyse_Smart_System.docx` | Stakeholderanalyse |

## Subprojecten

| Subproject | Repository | Beschrijving |
|---|---|---|
| Tkinter-desktopapp | `TKinter-application` | Python en Tkinter, Azure-thema, login, dashboard, simulatie en logboek |
| DMZ-gateway | `DMZ` | Flask op Raspberry Pi, `/sensor` en `/health` |
| MITM Worker | `MITM-server` | Cloudflare Worker, Node.js HTTP-compat, `pg`, Hyperdrive, D1 en KV |
| Pico W-firmware | `PICO` | MicroPython, WiFi, UDP, MQTT-experiment en BLE-bibliotheek |
| Azure-DB-Bridge | `Azure-DB-Bridge` | Legacy, niet actief |
| Organisatieprofiel | `.github` | Profiel-README en automatisch gegenereerde statistieken |
