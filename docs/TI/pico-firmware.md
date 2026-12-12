# Pico W-firmware en protocollen

> **Implementatie staat in een aparte repository:** `PICO`. Dit document beschrijft de huidige firmware, de ondersteunde protocollen en de openstaande punten.
>
> **Laatst gecontroleerd:** 2026-11-30, commit `6dd4fa7`.

## Bestanden

| Bestand | Doel | Status |
|---------|------|--------|
| `main.py` | Hoofdprogramma: WiFi, LDR en draaiknop uitlezen, JSON via UDP versturen | Werkend in het lokale testnetwerk |
| `drivers/wifi_driver.py` | WiFi-verbinding en UDP-client naar `192.168.137.1:8080` | Werkend |
| `HC-SR501.py` | PIR-sensor uitlezen en de waarde via MQTT publiceren | Experimenteel |
| `laser.py` | Laser aansturen en LDR-waarde printen | Experimenteel |
| `drivers/simple.py` | Fork van `umqtt.simple` | Bibliotheek |
| `drivers/robust.py` | Fork van `umqtt.robust` met reconnect-logica | Bibliotheek |
| `drivers/aioble/` | MicroPython `aioble`-BLE-stack | Bibliotheek, nog niet gebruikt door `main.py` |
| `config.py` | WiFi- en MQTT-instellingen | Bevat nu echte WiFi-gegevens |
| `testing/simple_server.py` | UDP-testserver op poort 8080 voor de host | Werkend |
| `testing/ble_testing.py` | BLE-scan op de host met `bleak`, zoekt naar `sensor one` | Experimenteel |

## Protocollen

### UDP (huidige hoofdroute)

`main.py` stuurt elke seconde een JSON-bericht naar `192.168.137.1:8080` en wacht maximaal drie seconden op een antwoord.

```json
{
    "version": "1.0",
    "request_id": "123456",
    "timestamp": "2026-11-30T12:00:00",
    "device": { "id": "pico-001" },
    "action": "sensor.measurement",
    "payloads": {
        "1": { "sensor": "light", "value": 1820, "unit": "raw" },
        "2": { "sensor": "draaiknop", "value": 32768, "unit": "raw" }
    },
    "auth": { "token": "YOUR_REAL_DEVICE_TOKEN" }
}
```

- `request_id` is `str(utime.ticks_ms())`, geen UUID v4.
- `timestamp` komt uit `utime.localtime()` en heeft geen tijdzone.
- Het `auth.token`-veld wordt door de Worker niet gelezen. De Worker verwacht een `Authorization`-header met een hubtoken.
- De UDP-testserver antwoordt met `{"status":"received"}`.

### MQTT (experiment)

`HC-SR501.py` publiceert de PIR-waarde elke tien seconden naar topic `pico/output`.

- Poort 8883 met TLS, of 1883 zonder TLS.
- Broker, gebruikersnaam en wachtwoord staan als placeholders in `config.py`.
- De client gebruikt de geforkte `umqtt`-drivers.
- Dit script is nog niet in `main.py` opgenomen en publiceert geen Worker-payload.

### BLE (experiment)

- De `aioble`-stack is als bibliotheek toegevoegd aan `drivers/aioble/`.
- Er is nog geen firmware-entrypoint dat BLE gebruikt.
- `testing/ble_testing.py` scant op de host met `bleak` naar een device met de naam `sensor one`.

## Configuratie en geheimen

`PICO/main.py` en `PICO/config.py` bevatten nu echte WiFi-gegevens in Git. Dat is in strijd met de eis dat geheimen nooit in een repository staan. De MQTT-waarden in `config.py` zijn nog placeholders.

Aanbevolen aanpak:

- Zet `config.py` in `.gitignore` en voeg een `config.example.py` toe.
- Gebruik per apparaat een eigen configuratie of provisioning-stap.
- Roteer de nu gecommitte WiFi-gegevens.

## Openstaande punten

- Lokaal protocol naar de DMZ; de DMZ verstuurt via HTTPS met het hubtoken.
- `request_id` als UUID v4.
- Offline queue en retry-logica.
- Device- en sensorregistratie: laat de DMZ devices en sensors aanmaken via `POST /api/provision-device`; de firmware moet de juiste `device.id` en sensornamen gebruiken.
- Eén gekozen lokaal protocol: UDP, MQTT of BLE. Nu staan alle drie naast elkaar.
- BLE-firmware met een eigen service en characteristic.
- MQTT-berichten omzetten naar het Worker-payloadformaat.
- Geheimen uit Git verwijderen en roteren.
