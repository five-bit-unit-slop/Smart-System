# DMZ Raspberry Pi-hub

**Implementatie:** `DMZ`.
**Status:** 2026-12-14, gecontroleerd tegen de huidige `main`.

## Rol

De DMZ is de hub. Hij doet de WiFi-onboarding van de Pico W via Bluetooth en draait de MQTT-bridge naar de Worker. De Pico W publiceert zelf op de broker; de DMZ zit niet meer in de datastroom.

## Bestanden

| Bestand | Doel |
|---|---|
| `dmz.py` | BLE WiFi-onboarding met `nus-client` |
| `bridge.py` | MQTT lezen, batchen en posten naar `/api/sensor-data` |
| `config.json` | Pico-naam, WiFi, MQTT- en Worker-instellingen |
| `deploy/` | `systemd`-units |

## Onboarding

`dmz.py` stuurt `wifi,<ssid>,<wachtwoord>` over BLE naar de Pico (`PICO_setup_ble`). De Pico antwoordt `ok,wifi,<ip>` of `err,...`. Daarna gaat de BLE-radio uit en publiceert de Pico via MQTT.

## MQTT-bridge

`bridge.py` leest met `mosquitto_sub` het topic uit de config (`pico/#`).

- Houdt de laatste waarde per geconfigureerde sensor bij.
- Post elke `batch_seconden` (standaard 5) een `sensor.measurement` met alle waarden.
- Stuurt bij een PIR-rising-edge een `sensor.alert` als `stuur_alerts` aan staat.
- Post met `Authorization: Bearer 5bus_h_...` naar `server_url`.

Er is geen SQLite-queue meer. Als de Worker niet bereikbaar is, blijven de waarden in het geheugen en probeert de volgende batch het opnieuw; een crash verliest ze.

## Discovery

De Pico broadcast `DMZ_DISCOVER_V1` op UDP-poort 5005. `bridge.py` antwoordt met het IP van de interface waar de vraag binnenkwam en `mqtt_port` 1883. De Pico bewaart dat in `broker.json`.

## Wat nog ontbreekt

- Lokaal alarm (`/alarm`, buzzer, LED).
- Authenticatie van de Pico W op de broker.
- Meerdere Pico's tegelijk onboarden; nu gaat er één naam per keer.
- Een offline buffer die een crash overleeft.

## Doelcommunicatie

```text
Pico W --BLE--> DMZ: wifi-onboarding
Pico W --MQTT--> broker --bridge.py + hubtoken--> Cloudflare Worker
Tkinter --HTTPS + gebruikerstoken--> Cloudflare Worker
```
