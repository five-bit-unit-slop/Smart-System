# Pico W-firmware

**Implementatie:** `PICO`.
**Status:** 2026-12-14, gecontroleerd tegen de huidige `main`.

## Bestanden

| Bestand | Doel |
|---|---|
| `main.py` | PIR en LDR uitlezen en via MQTT publiceren |
| `drivers/ble_driver.py` | WiFi-onboarding via BLE |
| `drivers/wifi_driver.py` | WiFi verbinden en `wifi.json` bewaren |
| `drivers/discovery.py` | Broker zoeken via UDP en `broker.json` bewaren |
| `drivers/simple.py`, `robust.py` | MQTT-client |
| `config.py` | MQTT-instellingen; optionele WiFi-fallback |
| `HC-SR501.py`, `laser.py` | Losse experimenten |
| `testing/` | Testservers en discovery-probe |

## Route

1. **WiFi:** eerst `wifi.json`, dan de fallback in `config.py`, anders BLE-onboarding. Zonder WiFi adverteert de Pico als `PICO_setup_ble`.
2. **Discovery:** de Pico broadcast `DMZ_DISCOVER_V1` op UDP-poort 5005. De DMZ antwoordt met IP en MQTT-poort; de Pico bewaart dat in `broker.json`. `config.mqtt_server` is de terugval.
3. **MQTT:** de Pico publiceert op `pico/output`.
4. **Meting:** elke 2 seconden, of direct bij een PIR-wijziging.

```json
{"pir": 1, "ldr": 41233}
```

Dit is geen Worker-envelope. `bridge.py` maakt er een `sensor.measurement` van en voegt het hubtoken toe.

Bij een MQTT-fout sluit de client, zoekt de Pico opnieuw de broker en probeert het na 5 seconden weer.

## Onboarding

`ble_driver.py` verwacht `wifi,<ssid>,<wachtwoord>` en antwoordt:

```text
ok,bezig
ok,wifi,<ip>
err,wifi,geen verbinding
```

Na een geslaagde onboarding gaat de BLE-radio uit. `nus-server` moet eenmalig op de Pico staan; zie de README van `PICO`.

## Nog niet

- Brokerauthenticatie en een device-credential.
- Meerdere Pico's met eigen device-naam en sensoren.
- Een lokale buffer als MQTT of WiFi wegvalt.
- Geheimen buiten Git houden en roteren.
