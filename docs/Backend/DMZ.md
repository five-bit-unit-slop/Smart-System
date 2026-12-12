# DMZ Raspberry Pi-hub

**Implementatie:** `DMZ` (Flask op een Raspberry Pi).
**Status:** 2026-12-12, gecontroleerd tegen de `main` van `DMZ`.

## Rol

De DMZ is de **hub** tussen de Pico W-devices en de Cloudflare Worker. De hub bezit het hubtoken (`5bus_h_...`) en is verantwoordelijk voor lokale alarmverwerking, offline buffering en het doorsturen van data.

Een hub heeft devices en een device heeft sensors. De Pico W is een device; de DMZ is de hub.

## Huidige implementatie

De Flask-applicatie luistert op poort 5000 en gebruikt een SQLite-wachtrij.

| Route | Methode | Status |
|---|---|---|
| `/sensor` | POST | Valideert JSON, `request_id` (UUID), `action` en `payloads`, zet de payload in de wachtrij en retourneert `{"status":"queued"}`. |
| `/health` | GET | Retourneert de wachtrijstatus, of forwarding actief is, de Bluetooth-status en het laatste forward-moment. |

Een achtergrondthread verstuurt de wachtrij elke 5 seconden in batches van 20 naar `POST /api/sensor-data` op de Worker, met het hubtoken.

- `2xx`: het item wordt uit de wachtrij verwijderd.
- `400`, `401`, `403`, `404`, `413`, `422`: het item wordt op `failed` gezet en niet opnieuw geprobeerd.
- Netwerkfouten en `5xx`: opnieuw proberen met exponentiële backoff, maximaal 300 seconden.

De wachtrij staat in `queue.db` (SQLite, WAL-modus). Configuratie gaat via omgevingsvariabelen:

| Variabele | Doel |
|---|---|
| `MITM_BASE_URL` | Basis-URL van de Worker |
| `HUB_TOKEN` | Hubtoken voor `/api/sensor-data` |
| `DMZ_DB` | Pad naar de SQLite-database |

Optioneel kan de DMZ elke meting als JSON-regel via Bluetooth SPP naar de Tkinter-app sturen. Dat is alleen voor lokaal alarm; de Worker blijft de opslag.

## Wat nog ontbreekt

- `POST /alarm` en lokale alarmhardware (buzzer, LED).
- Authenticatie van de Pico W op `/sensor`.
- Een gekozen lokaal protocol tussen Pico W en DMZ (HTTP, MQTT of BLE).
- Device-provisioning vanuit de DMZ zelf. Devices en sensors worden nu handmatig via de Worker-API aangemaakt; de DMZ roept deze endpoints nog niet aan.

## Doelcommunicatie

```text
Pico W (device) --lokaal HTTP/MQTT/BLE--> DMZ (hub) --HTTPS + hubtoken--> Cloudflare Worker
```

- **Pico W naar DMZ:** lokaal netwerkprotocol. De keuze tussen HTTP, MQTT en BLE is nog niet definitief.
- **DMZ naar Worker:** `POST /api/sensor-data` met het hubtoken.
- **Provisioning:** `POST /api/provision-device` en `POST /api/update-device`, aangeroepen met het hubtoken.
- **Worker naar DMZ:** commando's voor lokaal alarm en configuratie-updates.
- **Tkinter naar Worker:** leest data met een gebruikerstoken.

Een directe route van Pico W naar de Worker is pas mogelijk als device-scoped credentials zijn ingevoerd. Die bestaan nog niet.

## Beveiliging

- De DMZ heeft geen databasecredentials, alleen een hubtoken.
- Het hubtoken wordt alleen als SHA-256-hash opgeslagen en eenmalig uitgegeven bij hubregistratie.
- Lokale communicatie tussen Pico W en DMZ wordt beveiligd met mTLS of een pre-shared key. De keuze is nog niet gemaakt.
- De DMZ is fysiek bereikbaar. Schijfversleuteling en `systemd`-hardening zijn aanbevolen.
- De huidige `/sensor`-route accepteert JSON zonder authenticatie. Dat moet worden opgelost voordat de hub in gebruik gaat.

## Hardware en software

- Raspberry Pi, model nog te bepalen (4, 5 of Zero 2 W).
- Raspberry Pi OS Lite 64-bit of Ubuntu Server.
- Flask-applicatie met `/sensor`, `/health` en in de toekomst `/alarm`.
- `systemd`-service voor automatisch starten en herstarten.
- SQLite voor de lokale wachtrij (`measurements_queue`).
- Optioneel: Bluetooth SPP naar de Tkinter-app.
- Optioneel: buzzer en LED voor lokaal alarm.
