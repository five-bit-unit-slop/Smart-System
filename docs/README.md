# Documentatie

Deze repository bevat alleen documentatie. De implementatie staat in de repositories `MITM-server`, `DMZ`, `PICO` en `TKinter-application`. `Azure-DB-Bridge` is legacy en hoort niet bij de actieve architectuur.

**Status:** 2026-12-14.

## Structuur

```text
docs/
|-- Backend/
|   |-- DBs/
|   |   |-- Redesign/       # Doelschema voor TiDB
|   |   |   |-- SQLdb.md    # Databasedesign en relaties
|   |   |   `-- query.sql   # DDL en migratiestappen
|   |   |-- D1/             # Identiteitsschema (smart-system-identity)
|   |   |-- TiDB/           # Verouderd, alleen referentie
|   |   `-- Azure/          # Verouderd, alleen referentie
|   |-- MITM/
|   |   |-- MITM.md         # Architectuur, endpoints en onboarding
|   |   `-- MITM-roadmap.md # Roadmap en openstaande punten
|   `-- DMZ.md              # BLE-onboarding en MQTT-bridge
|-- Frontend/
|   `-- Tkinter.md          # Desktopapplicatie
|-- security/
|   |-- threat-model.md     # Dreigingsmodel
|   `-- infrastructure-plan.md
|-- TI/
|   |-- modules.md
|   |-- pico-firmware.md
|   `-- webtest.md
|-- Brand guidelines/
`-- bim/
```

## Waar begin je?

| Vraag | Document |
|---|---|
| Hoe werkt de MITM API? | [Backend/MITM/MITM.md](Backend/MITM/MITM.md) |
| Wat is er nog te doen? | [Backend/MITM/MITM-roadmap.md](Backend/MITM/MITM-roadmap.md) |
| Hoe ziet de database eruit? | [Backend/DBs/Redesign/SQLdb.md](Backend/DBs/Redesign/SQLdb.md) |
| Hoe werkt identiteit en login? | [Backend/DBs/D1/README.md](Backend/DBs/D1/README.md) |
| Hoe werkt de DMZ-hub? | [Backend/DMZ.md](Backend/DMZ.md) |
| Welke risico's zijn er? | [security/threat-model.md](security/threat-model.md) |
| Hoe wordt er gehost en geback-upt? | [security/infrastructure-plan.md](security/infrastructure-plan.md) |
| Hoe werkt de firmware? | [TI/pico-firmware.md](TI/pico-firmware.md) |

## Kern

- **Hub / gateway:** DMZ Raspberry Pi met een hubtoken (`5bus_h_`); `bridge.py` post de metingen.
- **Device:** Pico W achter een hub; `device.id` is de naam.
- **Sensor:** meetpunt op een device, bijvoorbeeld `light`.
- **MQTT:** Pico W publiceert op `pico/output`; de DMZ leest mee en stuurt batches naar de Worker.
- **MITM API:** Cloudflare Worker en de enige component met databasetoegang.
- **D1:** gebruikers, sessies, hubcredentials en activatiecodes.
- **TiDB:** gateways, devices, sensors, measurements en alerts.

De Worker gebruikt opaque bearer-tokens, geen JWT. Alleen SHA-256-hashes worden opgeslagen. Zie [Backend/MITM/MITM.md](Backend/MITM/MITM.md) voor endpoints, onboarding en limieten.

## Verouderde documenten

De schema's in `Backend/DBs/TiDB/` en `Backend/DBs/Azure/` zijn verouderd en blijven alleen als referentie staan. Het actieve schema staat in `Backend/DBs/Redesign/`.
