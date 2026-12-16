# MITM-server

**Implementatie:** `MITM-server` (Cloudflare Worker).
**Status:** 2026-12-14, gecontroleerd tegen de huidige `main`.

De MITM-server is de API tussen de DMZ-hub, de Tkinter-app en de databases. De Worker is de enige component met databasetoegang.

## Architectuur

```text
Pico W (device) --MQTT--> broker op DMZ --bridge.py + hubtoken--> Cloudflare Worker
                                                                   |-- Hyperdrive --> TiDB Cloud
                                                                   `-- D1 ---------> identiteit en tokens
Tkinter --HTTPS + gebruikerstoken--> Cloudflare Worker
```

- **D1** (`smart_system_identity`): gebruikers, sessies, hubcredentials en activatiecodes.
- **TiDB** (via Hyperdrive): gateways, devices, sensors, measurements en alerts.
- **KV** (`SETTINGS`): feature flags.

De Pico W publiceert PIR en LDR via MQTT op `pico/output`. `bridge.py` leest de broker en post batches naar de Worker. De DMZ heeft geen Flask-routes of SQLite-queue meer.

## Begrippen

| Begrip | Betekenis | Tabel |
|---|---|---|
| Hub / gateway | DMZ Raspberry Pi met hubtoken | `gateways` |
| Device | Pico W achter een hub; `device.id` is de naam | `devices` |
| Sensor | Meetpunt op een device, bijvoorbeeld `light` | `sensors` |

Een hub heeft devices, een device heeft sensors. Sensornamen zijn uniek per device. Devicenamen zijn niet uniek per hub.

## Endpoints

| Endpoint | Methode | Auth | Doel |
|---|---|---|---|
| `/health` | GET | geen | Controleert D1 en TiDB |
| `/auth/register` | POST | activatiecode | Maakt een gebruiker |
| `/auth/login/user` | POST | geen | Geeft een gebruikerstoken |
| `/auth/login/hub` | POST | gebruikerstoken | Maakt een hub en geeft een hubtoken |
| `/auth` | ANY | geen | Geeft 404 met de auth-routes |
| `/api/provision-device` | POST | hubtoken | Maakt een device met sensors |
| `/api/update-device` | POST | hubtoken of gebruikerstoken | Wijzigt een device en maakt of wijzigt sensors |
| `/api/delete` | POST | gebruikerstoken | Verwijdert een sensor, device of hub |
| `/api/sensor-data` | POST | hubtoken | Slaat metingen en alerts op |
| `/api/get-data` | POST | gebruikerstoken | Leest metingen en alerts |
| `/legacy/*` | ANY | geen | Geeft 404 |

Een verkeerde methode geeft 405. De meeste foutresponses bevatten een `auth`- of `error`-veld.

`/health` retourneert `{"status":"ok","hyperdrive":200}` als D1 en TiDB bereikbaar zijn. Is een van beide niet bereikbaar, dan is `hyperdrive` gelijk aan `500`.

## Onboarding

Vier stappen, in deze volgorde.

### 1. Gebruiker registreren

`POST /auth/register`

```json
{
    "username": "user",
    "password": "password",
    "activation_code": "XXXX-XXXX-XXXX"
}
```

De activatiecode moet ongebruikt en actief zijn. Registratie maakt de gebruiker en verbruikt de code in één D1-batch. Antwoord: `user_id`.

### 2. Inloggen

`POST /auth/login/user`

```json
{
    "username": "user",
    "password": "password"
}
```

Antwoord: `token` (`5bus_u_...`) en `expires_at`. Het token is een uur geldig.

### 3. Hub registreren

`POST /auth/login/hub` met `Authorization: Bearer 5bus_u_...`

Geen body. De server maakt een `gateway_id` en een hubtoken (`5bus_h_...`) in D1 en TiDB.

- Maximaal 3 actieve hubs per gebruiker.
- Het hubtoken wordt één keer teruggegeven.
- Elke aanroep maakt een nieuwe hub. Er is nog geen endpoint om hubs te bekijken, in te trekken of te roteren.
- Als de TiDB-insert mislukt, verwijdert de Worker de D1-rij weer.

### 4. Device en sensors registreren

`POST /api/provision-device` met `Authorization: Bearer 5bus_h_...`

```json
{
    "device": { "id": "pico-001" },
    "sensors": {
        "1": { "sensor": "light", "type": "ldr", "unit": "raw" },
        "2": { "sensor": "draaiknop", "type": "potentiometer", "unit": "raw" }
    }
}
```

Antwoord: `device_id` en de sensor-id's per sensornaam. Device en sensors worden in één transactie aangemaakt. De Worker genereert de UUID's; het `device.id` in de request is de naam. Een leeg `sensors`-object is toegestaan.

Devicenamen zijn niet uniek per hub. Een tweede aanroep met dezelfde `device.id` maakt een tweede device. Sensornamen zijn wel uniek per device. Houd devicenamen in de praktijk toch uniek: `update-device` selecteert op naam en pakt bij dubbele namen de eerste match.

## Device en sensors wijzigen

`POST /api/update-device` met het hubtoken of een gebruikerstoken. Een gebruikerstoken moet `gateway_id` meesturen en mag alleen een eigen hub updaten.

```json
{
    "device": { "id": "pico-001", "name": "pico-voordeur", "is_active": true },
    "sensors": {
        "1": { "sensor": "draaiknop", "type": "potentiometer", "unit": "raw", "is_active": false }
    }
}
```

- `device.id` is de huidige naam en selecteert het device.
- `device.name` en `device.is_active` zijn optioneel.
- `sensors` is optioneel. Per sensor zoekt de Worker op `(device_id, name)` en werkt bij of maakt aan; er is geen `ON CONFLICT`-upsert.
- `is_active: false` schakelt een sensor uit zonder hem te verwijderen.
- Een onbekend device geeft 404.

Sensors kunnen niet worden hernoemd. Maak een nieuwe sensor aan en schakel de oude uit.

## Verwijderen

`POST /api/delete` met een gebruikerstoken.

```json
{
    "gateway_id": "uuid",
    "device_id": "uuid",
    "sensor_id": "uuid"
}
```

- `gateway_id` is verplicht en moet van de gebruiker zijn.
- Alleen `gateway_id`: verwijdert de hele hub met devices, sensors, metingen en alerts, plus de D1-credentials.
- `device_id` erbij: verwijdert het device met zijn sensors, metingen en alerts.
- `device_id` en `sensor_id`: verwijdert alleen die sensor met metingen en alerts.
- `device_id` en `sensor_id` zijn de UUID's uit `/api/inventory`, niet de namen.
- Eerst gaan alerts en metingen weg, daarna sensors, devices en gateways, anders klagen de foreign keys.

## Sensordata

### Ontvangen

`POST /api/sensor-data` met een hubtoken.

```json
{
    "version": "1.0",
    "request_id": "6f1c2a9e-3b7d-4c1a-9e2f-8a4d5b6c7e8f",
    "timestamp": "2026-12-02T12:00:00Z",
    "device": { "id": "pico-001" },
    "action": "sensor.measurement",
    "payloads": {
        "1": { "sensor": "light", "value": 1820, "unit": "raw" }
    }
}
```

Voor `sensor.alert` bevat de payload `alert_type`, `severity` (`info`, `warning`, `critical`), een optionele `description` en een optionele `sensor`.

Validatie:

- `payloads`: object met 1-100 entries.
- `request_id`: 1-64 tekens. De databasekolom is `UUID`; gebruik een UUID v4, anders faalt de insert.
- `device.id`: 1-128, `sensor`: 1-64, `unit`: 1-16, `alert_type`: 1-64, `description`: maximaal 2000.
- `value`: eindig JSON-getal, geen string.
- `timestamp`: ISO-8601.

De server controleert de hub, het device en de sensor, en of de eenheid klopt. Metingen worden op `(request_id, sensor_id)` gededupliceerd; alerts niet. Alles wordt in één transactie opgeslagen. De Worker werkt `last_seen_at` van de hub en het device bij.

Statuscodes: `200` opgeslagen, `400` ongeldige body, `403` hub inactief, `404` device of sensor onbekend, `413` body te groot, `422` eenheid of severity ongeldig, `423` feature flag uit, `500` databasefout.

### Lezen

`POST /api/get-data` met een gebruikerstoken.

```json
{
    "version": "1.0",
    "action": "sensor.measurement",
    "gateway_id": "<uuid>",
    "device": { "id": "pico-001" },
    "limit": 50
}
```

De server controleert dat de hub bij de gebruiker hoort, zoekt het device en geeft de nieuwste metingen of alerts terug. `limit` is 1-100, standaard 50. Metingen worden op `measured_at` gesorteerd, alerts op `created_at`.

## Authenticatie

- Gebruikerstoken: `5bus_u_` + 64 hex, een uur geldig, opgeslagen als SHA-256-hash in D1 `UserSessions`.
- Hubtoken: `5bus_h_` + 64 hex, opgeslagen als SHA-256-hash in D1 `GatewayCredentials` en TiDB `gateways.hash`.
- Ruwe tokens worden alleen bij uitgifte teruggegeven.
- Hubtokens hebben in de huidige code geen automatische vervaltijd. De kolom `expires_at` bestaat, maar wordt bij uitgifte niet gevuld en bij validatie niet gecontroleerd.
- Er is geen limiet op het aantal gebruikerssessies. Een nieuwe login maakt een nieuwe sessie.
- Er is nog geen tokenrefresh, geen intrekking van gebruikerssessies en geen hubbeheer via de API.
- Wachtwoorden worden met scrypt gehasht via `@better-auth/utils/password`.
- Login gebruikt een dummy-hash en één generieke foutmelding tegen timing- en enumeratie-aanvallen.

## Feature flags

| Flag | Doel |
|---|---|
| `allow_login` | Inloggen en hubregistratie |
| `allow_registration` | Registratie |
| `allow_sensor_receiving` | Sensordata ontvangen |
| `allow_sensor_reading` | Sensordata lezen |

Alleen de waarde `true` schakelt een flag in. Staat een flag uit, dan retourneert de route `423`. Device-provisioning en updates zijn niet achter een flag geplaatst.

## Rate limiting en limieten

- `GLOBAL_LIMIT`: 60 requests per 60 seconden per IP, op alle routes.
- De limiet is per Cloudflare-locatie en approximate, geen harde globale quota.
- Request bodies: maximaal 64 KB.
- SQL is geparameteriseerd.

## Database

**D1 (`smart-system-identity`)**: `Users`, `UserSessions`, `GatewayCredentials`, `ActivationCodes`.

**TiDB (via Hyperdrive)**: `gateways`, `devices`, `sensors`, `measurements`, `alerts`.

D1 en TiDB hebben geen gedeelde transactie. Bij hubregistratie wordt de D1-rij verwijderd als de TiDB-insert mislukt.

## Status

**Geimplementeerd**

- Registratie met activatiecode, login en sessies.
- Hubregistratie met maximaal 3 actieve hubs per gebruiker.
- Device- en sensor-onboarding via de API.
- Sensordata ontvangen en lezen, met validatie, transacties en deduplicatie van metingen.
- MQTT-route: Pico W -> broker -> `bridge.py` -> Worker.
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
- CORS en security headers.
- Least-privilege databasegebruiker.
- Verwijderen van de legacy `users`-tabel en `gateways.owner_user_id` uit TiDB.
