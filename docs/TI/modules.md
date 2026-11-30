# Gebruikte modules

## Sensoren en actuatoren

| Module | Type | Aansluiting | Gebruik |
|--------|------|-------------|---------|
| HC-SR501 | PIR-bewegingssensor | Digitale input, nu GP0 | Bewegingsdetectie |
| HW-493 | Lasermodule | Digitale output, nu GP0 | Laserstraal voor de LDR |
| LDR | Lichtsensor | Analoge input, ADC0 / GP26 | Lichtniveau en laseronderbreking |
| Draaiknop (potentiometer) | Analoge input, ADC1 / GP27 | Simulatie van een instelwaarde |

## Controller en netwerk

| Onderdeel | Gebruik |
|-----------|---------|
| Raspberry Pi Pico W | MicroPython-firmware, WiFi |
| UDP naar poort 8080 | Huidige transport van meetwaarden naar een testserver |
| MQTT via `umqtt.simple` en `umqtt.robust` | Experiment voor de PIR-sensor |
| `aioble` | BLE-bibliotheek, nog niet in de hoofd firmware gebruikt |

## Protocollen

- **UDP:** huidige hoofdroute in `PICO/main.py` en `drivers/wifi_driver.py`.
- **MQTT:** gebruikt in `PICO/HC-SR501.py`, met TLS op poort 8883.
- **BLE:** alleen de bibliotheek en een scan-test op de host; nog geen firmware-entrypoint.

Zie `docs/TI/pico-firmware.md` voor de volledige firmware en protocollen.
