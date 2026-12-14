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
| MQTT naar `pico/output` | Huidige transport van PIR en LDR naar de broker |
| BLE (`nus-server`) | WiFi-onboarding door de DMZ |
| UDP-poort 5005 | Broker discovery |
| `aioble` | BLE-bibliotheek in `drivers/aioble/` |

## Protocollen

- **MQTT:** hoofdroute in `PICO/main.py` en `drivers/simple.py`.
- **BLE:** alleen voor de WiFi-onboarding.
- **UDP:** alleen voor discovery op poort 5005.

Zie `docs/TI/pico-firmware.md` voor de volledige firmware en protocollen.
