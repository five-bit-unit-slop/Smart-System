# Slim beveiligingssysteem voor woningen

Documentatie voor een slim beveiligingssysteem dat ongewenste toegang detecteert, een alarm activeert en gebeurtenissen vastlegt.

**Status:** 2026-12-14, gecontroleerd tegen de huidige `main` van `MITM-server`, `DMZ`, `PICO` en `TKinter-application`.

## Architectuur

```text
Pico W (device) --MQTT--> broker op DMZ --bridge.py + hubtoken--> Cloudflare Worker
                                                                    |-- Hyperdrive --> TiDB Cloud
                                                                    `-- D1 ---------> identiteit en tokens
Tkinter --HTTPS + gebruikerstoken--> Cloudflare Worker
```

De Worker is de enige component met databasetoegang. Elke Pico W publiceert PIR en LDR via MQTT op `pico/<apparaat>/output`, waarbij `apparaat` = `pico-` + de unieke chip-id. De DMZ doet alleen de WiFi-onboarding via Bluetooth; `bridge.py` leest de broker en post de metingen naar de Worker. Er is geen lokale queue meer.

## Begrippen

| Begrip | Betekenis | Opslag |
|---|---|---|
| Hub / gateway | DMZ Raspberry Pi met het hubtoken; `bridge.py` verstuurt de data | `gateways` (TiDB), `GatewayCredentials` (D1) |
| Device | Pico W achter een hub; `device.id` is de naam | `devices` (TiDB) |
| Sensor | Meetpunt op een device, bijvoorbeeld `light` | `sensors` (TiDB) |

Een hub heeft devices, een device heeft sensors. Sensornamen zijn uniek per device. Devicenamen zijn niet uniek per hub; twee devices met dezelfde naam kunnen naast elkaar bestaan.

## Onderdelen

| Onderdeel | Technologie | Status |
|---|---|---|
| **Pico W** | MicroPython, MQTT | PIR en LDR via MQTT. WiFi-onboarding via BLE, broker discovery via UDP. |
| **DMZ** | Raspberry Pi, nus-client, `mosquitto_sub` | BLE-onboarding en MQTT-bridge naar de Worker. Geen Flask-routes of SQLite-queue meer. |
| **MITM API** | Cloudflare Worker, Node.js HTTP-compat, `pg` | Gedeployed. Registratie, login, hubregistratie, device-provisioning, sensordata en reads geimplementeerd. |
| **TiDB Cloud** | PostgreSQL-compatibel | Tabellen `gateways`, `devices`, `sensors`, `measurements`, `alerts`, plus een legacy `users`. |
| **D1** | Cloudflare D1 (`smart-system-identity`) | `Users`, `UserSessions`, `GatewayCredentials`, `ActivationCodes`. |
| **Hyperdrive** | Cloudflare Hyperdrive | Binding geconfigureerd en getest. |
| **Tkinter** | Python, Tkinter | Login, dashboard, simulatie en logboek. MITM- en onboardingmodules aanwezig, nog niet in de GUI gekoppeld. |

## MITM API

De Worker heeft twee soorten clients: de hub (DMZ) met een hubtoken en de Tkinter-app met een gebruikerstoken.

| Endpoint | Methode | Auth | Doel |
|---|---|---|---|
| `/health` | GET | geen | Controleert D1 en TiDB |
| `/auth/register` | POST | activatiecode | Maakt een gebruiker |
| `/auth/login/user` | POST | geen | Geeft een gebruikerstoken |
| `/auth/login/hub` | POST | gebruikerstoken | Maakt een hub en geeft een hubtoken |
| `/auth` | ANY | geen | Geeft 404 met de auth-routes |
| `/api/provision-device` | POST | hubtoken | Maakt een device met sensors |
| `/api/update-device` | POST | hubtoken | Wijzigt een device en maakt of wijzigt sensors |
| `/api/sensor-data` | POST | hubtoken | Slaat metingen en alerts op |
| `/api/get-data` | POST | gebruikerstoken | Leest metingen en alerts |
| `/legacy/*` | ANY | geen | Geeft 404 |

Een verkeerde methode geeft 405. De meeste foutresponses bevatten een `auth`- of `error`-veld.

### Onboarding

Vier stappen, in deze volgorde:

1. `POST /auth/register` met een geldige activatiecode maakt een gebruiker.
2. `POST /auth/login/user` geeft een gebruikerstoken (`5bus_u_...`), een uur geldig.
3. `POST /auth/login/hub` met dat token maakt een hub en geeft `gateway_id` plus een hubtoken (`5bus_h_...`). Maximaal 3 actieve hubs per gebruiker. Het hubtoken wordt eenmalig teruggegeven.
4. `POST /api/provision-device` met het hubtoken maakt het device en alle sensors in één transactie. De Worker genereert de UUID's; `device.id` is de naam.

```json
{
    "device": { "id": "pico-001" },
    "sensors": {
        "1": { "sensor": "light", "type": "ldr", "unit": "raw" },
        "2": { "sensor": "draaiknop", "type": "potentiometer", "unit": "raw" }
    }
}
```

Een sensor toevoegen of wijzigen kan met `POST /api/update-device`. `device.id` is de huidige naam. Sensoren worden bijgewerkt op `(device_id, name)`; `is_active: false` schakelt een sensor uit zonder hem te verwijderen.

### Sensordata

`POST /api/sensor-data` met een hubtoken slaat metingen en alerts transactioneel op. Metingen worden gededupliceerd op `(request_id, sensor_id)`. `bridge.py` leest `pico/#` en post elke 5 seconden per pico een batch metingen; bij een PIR-rising-edge ook een alert. De `device.id` komt uit het topic (`pico/<apparaat>/output`); alleen apparaten uit `apparaten` in de DMZ-config worden geaccepteerd. `POST /api/get-data` met een gebruikerstoken leest de nieuwste data van een device.

De volledige request- en responsevoorbeelden staan in [docs/Backend/MITM/MITM.md](docs/Backend/MITM/MITM.md).

## Authenticatie en limieten

- Gebruikerstoken: `5bus_u_` + 64 hex, een uur geldig.
- Hubtoken: `5bus_h_` + 64 hex, langlevend. Er is nog geen verval, intrekking of rotatie via de API.
- Tokens hebben 256 bits entropie en worden alleen als SHA-256-hash opgeslagen.
- Wachtwoorden worden met scrypt gehasht. Login gebruikt een dummy-hash tegen timing-aanvallen.
- Rate limiting: `GLOBAL_LIMIT`, 60 requests per 60 seconden per IP, op alle routes.
- Request bodies: maximaal 64 KB.
- Feature flags in KV: `allow_login`, `allow_registration`, `allow_sensor_receiving`, `allow_sensor_reading`.

## Status

**Geimplementeerd**

- Registratie met activatiecode, login en sessies.
- Hubregistratie met maximaal 3 actieve hubs per gebruiker.
- Device- en sensor-onboarding via de API.
- Sensordata ontvangen en lezen, met validatie, transacties en deduplicatie van metingen.
- MQTT-route: Pico W -> broker -> `bridge.py` -> Worker.
- DMZ met BLE-onboarding en MQTT-bridge naar de Worker.
- Tkinter met MITM- en onboardingmodules (nog niet in de GUI).
- Feature flags, 64 KB bodylimiet en globale rate limiting.
- Tokens en wachtwoorden gehasht.

**Nog niet geimplementeerd**

- Device-scoped credentials voor de Pico W.
- Lokale alarmverwerking en offline buffering op de DMZ.
- Tkinter GUI-koppeling met de API; de onboardingmodule gaat nog uit van de oude DMZ `/sensor`-route.
- Hubbeheer: lijst, intrekken en roteren.
- Verval en intrekking van hubtokens; refresh en intrekking van gebruikerssessies.
- Idempotente alerts en Zod-validatie.
- Structured logging, metrics en alerting.
- CORS, security headers en een strengere rate-regel voor login.
- Least-privilege databasegebruiker en opruimen van legacy-identiteit in TiDB.

## Documentatie

| Bestand | Onderwerp |
|---|---|
| `docs/README.md` | Documentatie-index |
| `docs/Backend/MITM/MITM.md` | MITM-server, endpoints en onboarding |
| `docs/Backend/MITM/MITM-roadmap.md` | Roadmap en openstaande punten |
| `docs/Backend/DBs/Redesign/SQLdb.md` | TiDB-doelschema |
| `docs/Backend/DBs/Redesign/query.sql` | DDL voor het doelschema |
| `docs/Backend/DBs/D1/README.md` | D1-identiteitsschema |
| `docs/Backend/DMZ.md` | BLE-onboarding en MQTT-bridge |
| `docs/security/threat-model.md` | Dreigingsmodel |
| `docs/security/infrastructure-plan.md` | Hosting, back-ups en herstel |
| `docs/TI/pico-firmware.md` | Pico W-firmware en protocollen |
| `docs/Frontend/Tkinter.md` | Desktopapplicatie |

## Repositories

| Repository | Beschrijving |
|---|---|
| `MITM-server` | Cloudflare Worker met de MITM API |
| `DMZ` | BLE-onboarding en MQTT-bridge op de Raspberry Pi |
| `PICO` | MicroPython-firmware voor de Pico W |
| `TKinter-application` | Desktopapplicatie |
| `Azure-DB-Bridge` | Legacy, niet actief |
| `.github` | Organisatieprofiel en statistieken |
