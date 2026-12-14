# Tkinter-desktopapplicatie

**Implementatie:** `TKinter-application`.
**Status:** 2026-12-14, gecontroleerd tegen de huidige `main`.

## Functies

- Lokale login met PBKDF2-HMAC-SHA256.
- Dashboard met datum, tijd en een actief/inactief-toggle.
- Simulatie van deur, achterdeur, achterraam, garagedeur en alarm.
- Gebeurtenissenlogboek in `logboek.json`.
- Azure-thema; de app kiest `light`.

## Bestanden

| Bestand | Doel |
|---|---|
| `main.py` | GUI, lokale login en simulatie |
| `mitm.py` | Client voor de Worker-API |
| `onboarding.py` | Hub registreren, device provisionen en configs schrijven |
| `data.json` | Hashes en salt voor de lokale login |
| `pass_hash.py` | Hulpscript voor PBKDF2-hashes |
| `logboek.json` | Opgeslagen gebeurtenissen |
| `azure.tcl`, `theme/` | Azure-thema |

## Login

`data.json` bevat PBKDF2-HMAC-SHA256-hashes van de gebruikersnaam en het wachtwoord, met 600.000 iteraties en een 16-byte salt. De vergelijking gebruikt `hmac.compare_digest`.

## MITM-modules

`mitm.py` kan inloggen, een hub registreren, data lezen en een device provisionen. Tokens blijven in het geheugen. De base-URL komt uit `MITM_BASE_URL`.

`onboarding.py` maakt een `dmz.env`, een Pico-config en een `onboarding.json`, en roept `POST /api/provision-device` aan.

De GUI gebruikt deze modules nog niet; `main.py` werkt volledig lokaal. Let op: `onboarding.py` gaat nog uit van de oude DMZ met `/sensor` en `DMZ_DB`. Die Flask-routes en SQLite-queue bestaan niet meer.

## Nog niet

- GUI koppelen aan `mitm.py` en `onboarding.py`.
- Onboarding bijwerken voor de BLE/MQTT-route.
- Alerts in het dashboard.
- Multi-userondersteuning.
- Tests.
