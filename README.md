# Slim beveiligingssysteem voor woningen

Documentatie voor een slim beveiligingssysteem dat ongewenste toegang detecteert, een alarm activeert en gebeurtenissen vastlegt.

**Status:** 2026-12-12, gecontroleerd tegen de huidige `main` van `MITM-server` en `DMZ`.

## Architectuur

```text
Pico W (device) --lokaal--> DMZ / Raspberry Pi (hub) --HTTPS + hubtoken--> Cloudflare Worker
                                                                              |-- Hyperdrive --> TiDB Cloud
                                                                              `-- D1 ---------> identiteit en tokens
Tkinter --HTTPS + gebruikerstoken--> Cloudflare Worker
```

De Worker is de enige component met databasetoegang. De Pico W verstuurt in de huidige firmware nog UDP naar een lokale testserver. De DMZ heeft een SQLite-queue en forwarding naar de Worker, maar ontvangt nog geen data van de Pico W.

## Begrippen

| Begrip | Betekenis | Opslag |
|---|---|---|
| Hub / gateway | DMZ Raspberry Pi die devices beheert en het hubtoken bezit | `gateways` (TiDB), `GatewayCredentials` (D1) |
| Device | Pico W achter een hub; `device.id` is de naam | `devices` (TiDB) |
| Sensor | Meetpunt op een device, bijvoorbeeld `light` | `sensors` (TiDB) |

Een hub heeft devices, een device heeft sensors. Sensornamen zijn uniek per device. Devicenamen zijn niet uniek per hub; twee devices met dezelfde naam kunnen naast elkaar bestaan.

## Onderdelen

| Onderdeel | Technologie | Status |
|---|---|---|
| **Pico W** | MicroPython, WiFi, LDR, draaiknop | Prototype: UDP naar een lokaal test-IP. MQTT- en BLE-experimenten aanwezig. |
| **DMZ** | Raspberry Pi, Flask | SQLite-queue, forwarding naar de Worker met hubtoken en optionele Bluetooth naar Tkinter. Nog geen Pico-authenticatie of lokaal alarm. |
| **MITM API** | Cloudflare Worker, Node.js HTTP-compat, `pg` | Gedeployed. Registratie, login, hubregistratie, device-provisioning, sensordata en reads geimplementeerd. |
| **TiDB Cloud** | PostgreSQL-compatibel | Tabellen `gateways`, `devices`, `sensors`, `measurements`, `alerts`, plus een legacy `users`. |
| **D1** | Cloudflare D1 (`smart-system-identity`) | `Users`, `UserSessions`, `GatewayCredentials`, `ActivationCodes`. |
| **Hyperdrive** | Cloudflare Hyperdrive | Binding geconfigureerd en getest. |
| **Tkinter** | Python, Tkinter | Login, dashboard, simulatie en logboek. Nog geen API-koppeling. |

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
4. `POST /api/provision-device` met het hubtoken maakt het device en alle sensors in één transactie.

```json
{
    "device": { "id": "pico-001" },
    "sensors": {
        "1": { "sensor": "light", "type": "ldr", "unit": "raw" },
        "2": { "sensor": "draaiknop", "type": "potentiometer", "unit": "raw" }
    }
}
```

Een sensor toevoegen of wijzigen kan later met `POST /api/update-device`. Sensoren worden bijgewerkt op `(device_id, name)`; `is_active: false` schakelt een sensor uit zonder hem te verwijderen.

### Sensordata

`POST /api/sensor-data` met een hubtoken slaat metingen en alerts transactioneel op. Metingen worden gededupliceerd op `(request_id, sensor_id)`. `POST /api/get-data` met een gebruikerstoken leest de nieuwste data van een device.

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
- DMZ met SQLite-queue en forwarding naar de Worker met hubtoken.
- Feature flags, 64 KB bodylimiet en globale rate limiting.
- Tokens en wachtwoorden gehasht.

**Nog niet geimplementeerd**

- Device-scoped credentials voor de Pico W.
- Een lokaal protocol van Pico W naar de DMZ; de firmware gebruikt nog UDP naar een testserver.
- DMZ-authenticatie van de Pico W en een lokaal `/alarm`-endpoint.
- Tkinter-koppeling met de API.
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
| `docs/Backend/DMZ.md` | DMZ-hub en lokale fallback |
| `docs/security/threat-model.md` | Dreigingsmodel |
| `docs/security/infrastructure-plan.md` | Hosting, back-ups en herstel |
| `docs/TI/pico-firmware.md` | Pico W-firmware en protocollen |
| `docs/Frontend/Tkinter.md` | Desktopapplicatie |

## Repositories

| Repository | Beschrijving |
|---|---|
| `MITM-server` | Cloudflare Worker met de MITM API |
| `DMZ` | Flask-hub op de Raspberry Pi |
| `PICO` | MicroPython-firmware voor de Pico W |
| `TKinter-application` | Desktopapplicatie |
| `Azure-DB-Bridge` | Legacy, niet actief |
| `.github` | Organisatieprofiel en statistieken |
