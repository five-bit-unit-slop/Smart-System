# Tkinter-desktopapplicatie

> **Implementatie staat in een aparte repository:** `TKinter-application`. Dit document beschrijft de huidige applicatie en de bekende problemen.
>
> **Laatst gecontroleerd:** 2026-11-30, commit `e6c6561`.

## Functies

- Login met een gebruikersnaam en wachtwoord.
- Dashboard met datum, tijd en een actief/inactief-toggle.
- Simulatie van de deur, achterdeur, achterraam en garagedeur.
- Simulatie van een alarm.
- Gebeurtenissenlogboek in `logboek.json`, met een venster om het logboek te bekijken.
- Azure ttk-thema. De applicatie kiest `light`; het donkere thema wordt meegeleverd.

## Bestanden

| Bestand | Doel |
|---------|------|
| `main.py` | Applicatie en GUI |
| `azure.tcl` | Laadt het lichte en donkere Azure-thema |
| `theme/light/`, `theme/dark/` | Thema-assets en tcl-bestanden |
| `data.json` | Gehashte gebruikersnaam, gehasht wachtwoord en salt |
| `pass_hash.py` | Hulpscript om PBKDF2-hashes te maken |
| `logboek.json` | Opgeslagen gebeurtenissen |
| `AZURE-LICENSE.txt` | Licentie van het Azure-thema |

## Inloggegevens

De applicatie slaat geen platte gebruikersnaam of wachtwoord op. `data.json` bevat:

- `Users[0].name`: PBKDF2-hash van de gebruikersnaam.
- `Users[0].pass`: PBKDF2-hash van het wachtwoord.
- `Validation[0].salt`: 16-byte salt als hex.

De hashes worden berekend met PBKDF2-HMAC-SHA256, 600.000 iteraties en een 16-byte salt. De vergelijking gebruikt `hmac.compare_digest`.

`pass_hash.py` leest de salt uit `data.json` en print hashes voor invoer. Gebruik hetzelfde recept voor gebruikersnaam en wachtwoord.

De README van de repository noemt nog `user` / `SuperP4ss!`. Die gegevens horen bij een eerdere versie en komen niet overeen met de huidige `data.json`.

## Bekende problemen

Op commit `e6c6561` start de applicatie niet:

- `main.py` heeft een verkeerde indentatie in `open_achterdeur` en `onclick_alarm_activate` (regels 119, 136 en 137), waardoor Python een `IndentationError` geeft.
- `datetime` wordt gebruikt in `log_gebeurtenis` en `update_datetime`, maar niet geimporteerd.
- De knop `Bekijk gebeurtenissenlogboek` wordt aangemaakt binnen `toon_logboek()` en verschijnt daardoor nooit op het dashboard.
- De login gebruikt hashes van gebruikersnaam en wachtwoord. Zonder de juiste invoer en bijbehorende salt is inloggen niet mogelijk.
- Er zijn geen tests.

## Koppeling met de backend

De applicatie werkt volledig lokaal. Er is geen API-koppeling met de Cloudflare Worker:

- Geen login via `/auth/login/user`.
- Geen gatewayregistratie via `/auth/login/hub`.
- Geen ophalen van metingen of alerts via `/api/get-data`.
- Geen gebruik van de `5bus_u_`-tokens.

De Worker ondersteunt deze routes inmiddels wel. De volgende stap is om de applicatie deze endpoints te laten gebruiken en de lokale `data.json`-login te vervangen of als offline fallback te gebruiken.

## Openstaande punten

- Syntax- en importfouten oplossen.
- Logboekknop op de juiste plaats aanmaken.
- README bijwerken met de actuele inloggegevens of het hashproces.
- API-koppeling met de Worker voor login, status, metingen en alerts.
- Alertweergave in het dashboard.
- Multi-userondersteuning.
- Configuratie via omgevingsvariabelen of een configbestand.
