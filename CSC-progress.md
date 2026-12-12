# CSC-progress

> **Legenda:** `[x] Doc` = documentatie af, `[x] Code` = code geimplementeerd, `[ ]` = nog niet begonnen.
> De implementatie staat in de repositories `MITM-server`, `DMZ`, `PICO` en `TKinter-application`.

**Laatste update:** 2026-12-12

## MITM API (Cloudflare Worker)

- [x] Code MITM API online op Cloudflare Workers.
- [x] Code `GET /health` controleert D1 en TiDB.
- [x] Code `POST /auth/register` met feature flag, activatiecode, gebruikersnaam- en wachtwoordbeleid en scrypt.
- [x] Code `POST /auth/login/user` met D1, scrypt, dummy-hash en een sessietoken van een uur.
- [x] Code `POST /auth/login/hub` met gebruikerssessie, D1- en TiDB-registratie, rollback en maximaal 3 actieve hubs per gebruiker.
- [x] Code `POST /api/provision-device`: device en sensors in één transactie, met hubtoken.
- [x] Code `POST /api/update-device`: device wijzigen en sensors upserten op `(device_id, name)`.
- [x] Code `POST /api/sensor-data`: hubtoken valideren, metingen en alerts transactioneel opslaan, metingen dedupliceren op `(request_id, sensor_id)` en `last_seen_at` bijwerken.
- [x] Code `POST /api/get-data`: gebruikerstoken valideren, eigenaarschap van de expliciete `gateway_id` controleren en metingen of alerts lezen.
- [x] Code `/auth` retourneert 404 met een verwijzing naar de juiste routes.
- [x] Code `/legacy/*` retourneert 404.
- [x] Code `pg`-driver via Hyperdrive en D1-binding `smart_system_identity`.
- [x] Code Opaque bearer-tokens: `5bus_u_` en `5bus_h_`, alleen SHA-256-hashes opgeslagen.
- [x] Code Rate limiting: `GLOBAL_LIMIT`, 60 requests per 60 seconden per IP.
- [x] Code 64 KB bodylimiet op de routes die een body lezen.
- [ ] Code Hubbeheer: hubs lijsten, intrekken en roteren.
- [ ] Code Verval en intrekking van hubtokens.
- [ ] Code Tokenrefresh en intrekking van gebruikerssessies.
- [ ] Code Device-scoped credentials voor de Pico W.
- [ ] Code Zod-validatie en UUID-validatie van `request_id`.
- [ ] Code Structured logging, metrics en alerting.
- [ ] Code CORS en security headers.
- [ ] Code Scrypt-benchmark binnen de Workers-limieten.

## Databases

- [x] Doc TiDB-doelschema: `gateways`, `devices`, `sensors`, `measurements`, `alerts`.
- [x] Code Vijf doeltabellen gedeployed naar TiDB Cloud via Hyperdrive.
- [x] Doc D1-identiteitsschema: `Users`, `UserSessions`, `GatewayCredentials`, `ActivationCodes`.
- [x] Code D1-identiteitsschema gedeployed naar `smart-system-identity`.
- [x] Code `UNIQUE(request_id, sensor_id)` op `measurements`.
- [x] Code `received_at` op `alerts`.
- [ ] Code Legacy `users` en `gateways.owner_user_id` uit TiDB verwijderen.
- [ ] Code Least-privilege databasegebruiker instellen.
- [ ] Code Back-upherstel testen met een snapshotrestore.

## DMZ Gateway (Raspberry Pi)

- [x] Code Flask-server met `POST /sensor` en `GET /health` op poort 5000.
- [x] Code SQLite-buffer (`measurements_queue`).
- [x] Code Forwarding naar de MITM API met hubtoken.
- [x] Code Automatische synchronisatie met retry en backoff.
- [x] Code `systemd`-serviceconfiguratie.
- [x] Code Healthcheck met wachtrij- en forwardstatus.
- [x] Code Optionele Bluetooth-koppeling naar de Tkinter-app.
- [ ] Doc Ontwerp voor `POST /alarm` en lokale alarmhardware.
- [ ] Code Lokale alarmhardware (buzzer, LED).
- [ ] Code Authenticatie van Pico W op het lokale pad.

## Pico W-firmware

- [x] Code WiFi-verbinding.
- [x] Code ADC-lezingen voor LDR en draaiknop.
- [x] Code UDP-verzending naar een hardcoded IP en poort.
- [x] Code MQTT-drivers en PIR-experiment.
- [x] Code `aioble`-BLE-bibliotheek en host-side BLE-scan.
- [ ] Code Lokaal protocol naar de DMZ; de DMZ verstuurt via HTTPS met het hubtoken.
- [ ] Code Device-credential dat de Worker accepteert.
- [ ] Code Device- en sensorregistratie: laat de DMZ ze aanmaken via `POST /api/provision-device`; de firmware moet de juiste `device.id` en sensornamen gebruiken.
- [ ] Code `request_id` als UUID v4.
- [ ] Code Offline queue en retry-logica.
- [ ] Code BLE-firmware met service en characteristic.
- [ ] Code WiFi-geheimen uit Git verwijderen en roteren.

## Tkinter-desktopapplicatie

- [x] Code PBKDF2-HMAC-SHA256-login met 600.000 iteraties en 16-byte salt.
- [x] Code Azure light-thema; dark-thema meegeleverd.
- [x] Code Dashboard met actief/inactief-toggle, datum en tijd.
- [x] Code Simulatie van deur, achterdeur, achterraam, garagedeur en alarm.
- [x] Code Gebeurtenissenlogboek in `logboek.json` met logboekvenster.
- [ ] Code Syntaxfout in `main.py` oplossen (regels 119, 136 en 137).
- [ ] Code Ontbrekende `datetime`-import oplossen.
- [ ] Code Logboekknop op het dashboard plaatsen.
- [ ] Code API-koppeling met de MITM-server voor login, status, sensordata en alerts.
- [ ] Code Alertweergave in het dashboard.
- [ ] Code Multi-userondersteuning.
- [ ] Code Configuratie via omgevingsvariabelen of configbestand.

## Beveiliging en infrastructuur

- [x] Doc Dreigingsmodel bijgewerkt voor D1, TiDB, Hyperdrive en tokens.
- [x] Doc Infrastructuurplan bijgewerkt voor D1, TiDB en Hyperdrive.
- [x] Doc MITM-documentatie en roadmap herschreven.
- [x] Code Local connection string buiten Git en secrets in Worker-bindings.
- [x] Code Tokens gehasht opslaan in D1 en TiDB.
- [x] Code Rate limiting op alle routes.
- [x] Code Gatewaylimiet van 3 actieve hubs per gebruiker.
- [ ] Code TiDB-firewall beperken tot Hyperdrive-IP-ranges.
- [ ] Code Monitoring en alerting voor uptime, logs, metrics en Hyperdrive.
- [ ] Code Geheimen uit de Pico-repository verwijderen en roteren.
- [ ] Code Legacy-identiteit uit TiDB verwijderen.
- [ ] Code Tokenrefresh en intrekking voor gebruikerssessies.
