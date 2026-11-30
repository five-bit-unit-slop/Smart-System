# CSC-progress

> **Legenda:** `[x] Doc` = documentatie af, `[x] Code` = code geimplementeerd, `[ ]` = nog niet begonnen.
> De implementatie staat in de repositories `MITM-server`, `DMZ`, `PICO` en `TKinter-application`. Deze tracker volgt de documentatie en de bekende implementatiestatus.

## Backend en database

- [x] Doc TiDB Cloud-database aangemaakt (Serverless tier, PostgreSQL-compatibel, public preview).
- [x] Doc Doelschema gedefinieerd in `docs/Backend/DBs/Redesign/`: `gateways`, `devices`, `sensors`, `measurements`, `alerts`.
- [x] Doc Oude TiDB-, Azure- en D1-schemas gemarkeerd als verouderd.
- [x] Code Vijf doeltabellen gedeployed naar TiDB Cloud via Hyperdrive.
- [x] Doc Vastgelegd dat de huidige TiDB-database nog een legacy `users`-tabel en `gateways.owner_user_id` bevat.
- [ ] Code Legacy `users` en `gateways.owner_user_id` uit TiDB verwijderen.
- [x] Doc D1-identiteitsschema gedefinieerd: `Users`, `UserSessions`, `GatewayCredentials`.
- [x] Code D1-identiteitsschema gedeployed naar `smart-system-identity`.
- [x] Doc D1 is de bron van waarheid voor gebruikers, sessies en gateway-credentials.
- [x] Doc Deduplicatie via `(request_id, sensor_id)`.
- [x] Code Deduplicatie in de Worker geimplementeerd.
- [ ] Code `UNIQUE`-constraint op `measurements` aanpassen van `request_id` naar `(request_id, sensor_id)`.
- [ ] Code Device- en sensor-onboarding in TiDB implementeren.

## MITM API (Cloudflare Worker, repository `MITM-server`)

- [x] Code MITM API online op Cloudflare Workers.
- [x] Code `GET /health` controleert D1 en TiDB en retourneert 200 of 500.
- [x] Code `POST /auth/register` geimplementeerd met feature flag, validatie, unieke gebruikersnaam en scrypt.
- [x] Code `POST /auth/login/user` geimplementeerd met D1, scrypt en sessietoken.
- [x] Code `POST /auth/login/hub` geimplementeerd: gebruikerssessie controleren, gateway in D1 en TiDB aanmaken met rollback.
- [x] Code `POST /api/sensor-data` geimplementeerd: hubtoken valideren, metingen en alerts inserten, duplicaten overslaan en `last_seen_at` bijwerken.
- [x] Code `POST /api/get-data` geimplementeerd: gebruikerstoken valideren en metingen of alerts lezen.
- [x] Code `GET /auth` retourneert 404 met een verwijzing naar de juiste routes.
- [x] Code `pg`-driver geintegreerd en werkend via Hyperdrive.
- [x] Code Hyperdrive-binding geconfigureerd voor productie.
- [x] Code `localConnectionString` lokaal, niet in Git.
- [x] Code D1-binding `smart_system_identity` actief voor registratie, login, sessies en gateway-authenticatie.
- [x] Code Opaque bearer-tokens ingevoerd: `5bus_u_` en `5bus_h_`, alleen SHA-256-hashes opgeslagen.
- [x] Code `/legacy/*`-routes verwijderd en 404 gemaakt.
- [ ] Code Transacties voor measurement- en alert-inserts.
- [ ] Code Device- en sensor-onboarding.
- [ ] Code Token refresh, intrekking en rotatie.
- [ ] Code Rate limiting op alle publieke endpoints.
- [ ] Code Zod-validatie voor alle endpoints.
- [ ] Code Structured logging en monitoring.
- [ ] Code Scrypt-benchmark binnen de Workers CPU- en geheugenlimieten.
- [ ] Code Timing-safe wachtwoordvergelijking controleren.
- [ ] Code Meerdere gateways per gebruiker ondersteunen.

## DMZ Gateway (Raspberry Pi, repository `DMZ`)

- [x] Code Flask-server met `POST /sensor` en `GET /health` op poort 5000.
- [ ] Doc Ontwerp voor `POST /alarm`, SQLite-buffering en forwarding.
- [ ] Code SQLite-buffer (`measurements_queue`).
- [ ] Code Forwarding naar de MITM API met hubtoken.
- [ ] Code Automatische synchronisatie na herstel van de verbinding.
- [ ] Code `systemd`-serviceconfiguratie.
- [ ] Code Healthcheckmonitoring.
- [ ] Code Lokale alarmhardware (buzzer, LED).
- [ ] Code Authenticatie van Pico W op het lokale pad.

## Tkinter-desktopapplicatie (repository `TKinter-application`)

- [x] Code PBKDF2-HMAC-SHA256-login met 600.000 iteraties en 16-byte salt.
- [x] Code Gehashte gebruikersnaam en wachtwoord in `data.json`, plus hulpscript `pass_hash.py`.
- [x] Code Azure light-thema; dark-thema meegeleverd.
- [x] Code Dashboard met actief/inactief-toggle, datum en tijd.
- [x] Code Simulatie van deur, achterdeur, achterraam en garagedeur.
- [x] Code Alarmsimulatie.
- [x] Code Gebeurtenissenlogboek in `logboek.json` met logboekvenster.
- [ ] Code Syntaxfout in `main.py` oplossen (regels 119, 136 en 137).
- [ ] Code Ontbrekende `datetime`-import oplossen.
- [ ] Code Logboekknop op het dashboard plaatsen.
- [ ] Code API-koppeling met de MITM-server voor login, status, sensordata en alerts.
- [ ] Code Alertweergave in het dashboard.
- [ ] Code Multi-userondersteuning.
- [ ] Code Configuratie via omgevingsvariabelen of configbestand.

## Hardware, TI en Pico W-firmware (repository `PICO`)

- [x] Doc Pico W-basiscommunicatie (LAN-test) en sensormodules (PIR, laser, LDR, draaiknop).
- [x] Code WiFi-verbinding.
- [x] Code ADC-lezingen voor LDR en draaiknop.
- [x] Code UDP-verzending naar een hardcoded IP en poort.
- [x] Code MQTT-drivers (`umqtt.simple` en `umqtt.robust`) en PIR-experiment met TLS.
- [x] Code `aioble`-BLE-bibliotheek en host-side BLE-scan met `bleak`.
- [ ] Code HTTPS-client voor directe communicatie met de Worker.
- [ ] Code Device-credential dat de Worker accepteert.
- [ ] Code Device-provisioning en onboarding.
- [ ] Code `request_id` als UUID v4.
- [ ] Code Offline queue en retry-logica.
- [ ] Code BLE-firmware met service en characteristic.
- [ ] Code WiFi-geheimen uit Git verwijderen en roteren; MQTT-configuratie via een voorbeeldbestand.
- [ ] Code Fysieke alarmhardware (buzzer, LED) op de DMZ.
- [ ] Code Toegangscontrolehardware (RFID of keypad) op de DMZ.

## Beveiliging en infrastructuur

- [x] Doc Dreigingsmodel (`docs/security/threat-model.md`) bijgewerkt voor D1, TiDB, Hyperdrive en tokens.
- [x] Doc Infrastructuurplan (`docs/security/infrastructure-plan.md`) bijgewerkt voor D1, TiDB en Hyperdrive.
- [x] Doc MITM-beveiligingsroadmap (`docs/Backend/MITM/MITM-roadmap.md`) herschreven.
- [x] Code Hyperdrive-connection string via Cloudflare Worker-binding.
- [x] Code `localConnectionString` lokaal, niet in Git.
- [x] Code Tokens gehasht opslaan in D1 en TiDB.
- [ ] Code TiDB Cloud-firewall beperken tot Hyperdrive-IP-ranges.
- [ ] Code Back-upherstel testen met een snapshotrestore. Point-in-time recovery is niet beschikbaar op de Starter-tier.
- [ ] Code Monitoring en alerting voor uptime, logs, metrics en Hyperdrive-poolgebruik.
- [ ] Code Rate limiting en Zod-invoervalidatie.
- [ ] Code Tokenrotatie en intrekkingsflow.
- [ ] Code Geheimen uit de Pico-repository verwijderen en roteren.
- [ ] Code Legacy-identiteit uit TiDB verwijderen.

---

**Laatste update:** 2026-11-30
**Volgende mijlpaal:** Device- en sensor-onboarding, device-credentials voor de Pico W, transacties, rate limiting en het afstemmen van de deduplicatie-constraint.
