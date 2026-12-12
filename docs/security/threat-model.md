# Dreigingsmodel - Smart Home Security

**Verantwoordelijke:** CSC
**Status:** concept
**Laatst gecontroleerd:** 2026-12-12

## 1. Architectuur

**Doelarchitectuur:**

```text
Pico W (device)
      |
      | lokaal protocol
      v
Raspberry Pi (DMZ, hub)
      |
      | HTTPS + hubtoken
      v
Cloudflare Worker (MITM API)
      |
      +--> Hyperdrive -> TiDB Cloud (sensordata)
      |
      `--> D1 (gebruikers, sessies, hubcredentials)

Tkinter-app
      |
      | HTTPS + gebruikerstoken
      v
Cloudflare Worker
```

**Huidige implementatie:**

```text
Pico W -> UDP (lokaal LAN) -> 192.168.137.1:8080 (testserver)
Cloudflare Worker -> Hyperdrive -> TiDB Cloud (insert en read)
Cloudflare Worker -> D1 (registratie, login, sessies, hubcredentials)
Tkinter -> lokaal (geen API)
DMZ Flask -> /sensor en /health (SQLite-queue en forwarding, geen auth)
```

De Worker is de enige component met databasetoegang. Pico W, DMZ en Tkinter hebben geen databasecredentials.

De Worker gebruikt opaque bearer-tokens in plaats van JWT. Gebruikerstokens hebben het prefix `5bus_u_`, hubtokens `5bus_h_`. Alleen SHA-256-hashes staan in D1 en TiDB.

## 2. Te beschermen onderdelen

- Pico W-devices en firmware.
- Raspberry Pi (DMZ): fysieke toegang, hubtoken en lokale opslag.
- Gebruikersaccounts in D1.
- Sessietokens en hubcredentials in D1.
- Toegangsgegevens zoals Hyperdrive- en D1-credentials, en de WiFi- en MQTT-gegevens van de Pico W.
- MITM API (Cloudflare Worker).
- TiDB Cloud-database met sensordata.
- Netwerkcommunicatie.
- Alarmsysteem op de DMZ.

## 3. Belangrijkste dreigingen

| Dreiging | Gevolg | Maatregel en status |
|---|---|---|
| Tkinter-applicatie hacken | Ongeautoriseerde acties | Login met scrypt en D1 is geimplementeerd. De Tkinter-app gebruikt de API nog niet. Rolgebaseerde autorisatie ontbreekt. |
| Netwerkverkeer onderscheppen | Gegevens uitlekken of wijzigen | TLS is actief voor Cloudflare edge, Hyperdrive en TiDB. Pico W gebruikt nog UDP zonder TLS naar een lokale testserver. |
| Toegangsgegevens kopieren | Ongewenste toegang | Cloudflare-secrets staan in Worker-bindings. Geen databasecredentials in clients. **Let op:** WiFi-gegevens staan nu in `PICO/main.py` en `PICO/config.py` in Git. |
| MITM API misbruiken | Systeem of gegevens manipuleren | Auth-, data- en provisioningsroutes valideren tokens in D1. Alle routes zijn rate-limited en bodies zijn begrensd op 64 KB. Zod-validatie, structured logging en metrics ontbreken nog. |
| Hubtoken misbruiken | Devices aanmaken of data versturen namens een hub | Een hubtoken werkt alleen voor de eigen `gateway_id`. Maximaal 3 actieve hubs per gebruiker. Hubtokens hebben nog geen automatische vervaltijd en er is geen intrekkings- of rotatie-endpoint. |
| Raspberry Pi manipuleren | Lokaal alarm uitschakelen of buffer lezen | Fysieke beveiliging, schijfversleuteling en `systemd`-hardening zijn aanbevolen, nog niet geimplementeerd. |
| Pico W manipuleren | Valse meetgegevens versturen | Er is nog geen device-scoped credential. De Worker vertrouwt op het hubtoken en op bestaande device- en sensorrijen. Deduplicatie op `(request_id, sensor_id)` is geimplementeerd. Plausibiliteitschecks ontbreken. |
| Verkeerde of dubbele metingen | Vervuilde data | Metingen worden transactioneel opgeslagen en gededupliceerd op `(request_id, sensor_id)`; het schema heeft daarvoor een samengestelde `UNIQUE`. Alerts zijn nog niet idempotent. |
| TiDB onbevoegd benaderen | Gegevens uitlekken of wijzigen | Alleen de Worker heeft databasetoegang via Hyperdrive. Een least-privilege databasegebruiker is nog niet geconfigureerd. |
| D1 onbevoegd benaderen | Accounts overnemen | D1 is alleen via de Worker-binding toegankelijk. Sessietokens worden gehasht opgeslagen en verlopen na een uur. |
| Geheimen lekken via GitHub | Accounts of systemen overnemen | `wrangler.jsonc` bevat geen connection string. `localConnectionString` staat lokaal en niet in Git. De Pico-repository bevat wel echte WiFi-gegevens. |
| Hyperdrive-connection string lekken | Databasetoegang | Alleen beschikbaar als Worker-binding. De connection string wordt niet gelogd. |
| Token replay | Sessie of hub overnemen | Tokens zijn 256-bit en worden gehasht opgeslagen. Gebruikerssessies verlopen na een uur, maar hebben geen expliciete refresh of intrekking. Hubtokens zijn langlevend en kunnen niet via de API worden ingetrokken. |

## 4. Beveiligingseisen

- Authenticatie voor alle clients:
  - Pico W: device-scoped credential. **Nog niet geimplementeerd.** De firmware gebruikt UDP en een token in de payload dat de Worker negeert.
  - DMZ: hubtoken. **De Worker valideert hubtokens; de DMZ forwardt data met het hubtoken. `/sensor` is lokaal nog onbeveiligd.**
  - Tkinter: login met sessietoken. **Login en sessievalidatie zijn geimplementeerd; de app gebruikt ze nog niet.**
- Autorisatie voor beveiligingsacties (Admin/User-rollen). **Nog niet geimplementeerd.**
- Versleutelde netwerkcommunicatie (TLS end-to-end). **Deels:** Cloudflare edge, Hyperdrive en TiDB gebruiken TLS. De lokale route van Pico W naar de DMZ bestaat nog niet; het huidige UDP-verkeer is niet versleuteld.
- Veilige opslag van wachtwoorden:
  - Tkinter: PBKDF2-HMAC-SHA256 met 600.000 iteraties. **Geimplementeerd.**
  - Worker: scrypt via `@better-auth/utils`. **Geimplementeerd.**
  - Argon2id via WebAssembly is mogelijk, maar niet in gebruik. **Benchmark en keuze nog open.**
- Geen API-sleutels, wachtwoorden of connection strings in Git. **Deels:** Cloudflare en databasegegevens staan buiten Git, maar de Pico-repository bevat echte WiFi-gegevens.
- Invoervalidatie op alle API-endpoints. **Deels:** handmatige validatie in de auth-, data- en provisioningsroutes. Zod-schema's ontbreken.
- Belangrijke gebeurtenissen loggen met structured JSON naar Cloudflare Logs. **Nog niet geimplementeerd.** Observability staat aan, maar de code logt met `console.log`.
- Database alleen toegankelijk via de Worker. **Geimplementeerd.**
- Pico W authenticeert niet rechtstreeks bij de database. **Geimplementeerd.**
- Deduplicatie van metingen. **In de Worker en in het schema geimplementeerd op `(request_id, sensor_id)`. Alerts zijn nog niet idempotent.**
- Rate limiting op publieke endpoints. **Geimplementeerd:** `GLOBAL_LIMIT`, 60 requests per 60 seconden per IP op alle routes. Een strengere regel voor loginpogingen is nog aanbevolen.
- Healthcheck die de databaseconnectiviteit controleert. **Geimplementeerd:** `/health` controleert D1 en TiDB en retourneert de status van beide.
- Back-up en herstel:
  - TiDB Cloud Starter maakt dagelijkse snapshots.
  - Point-in-time recovery is op de Starter-tier niet beschikbaar.
  - Herstel gebeurt door een snapshot naar een nieuwe instantie te restoren.

## 5. Nog te bepalen

- Hoe wordt de lokale communicatie tussen Pico W en DMZ beveiligd? (mTLS, pre-shared key of geen?)
- Hoe worden Pico W-devices geidentificeerd bij onboarding? (devicecertificaat, QR-code of uniek secret?)
- Welke toegangscontroletechnologie wordt gebruikt? (RFID, keypad of pincode)
- Hoe worden hubtokens ingetrokken en geroteerd?
- Wat gebeurt er bij netwerkuitval? (DMZ-buffering blijft werken; lokaal alarm is nog niet geimplementeerd)
- Wordt Argon2id via WASM toegevoegd als scrypt te veel CPU kost?
- Wordt UDP vervangen door HTTPS, MQTT of BLE?

## 6. Conclusie

De Worker valideert tokens, registreert gebruikers en hubs, maakt devices en sensors aan, slaat metingen en alerts transactioneel op en dedupliceert metingen op `(request_id, sensor_id)`. Alle routes zijn rate-limited en request bodies zijn begrensd. De belangrijkste openstaande punten zijn device-credentials voor de Pico W, HTTPS in plaats van UDP, het verwijderen van echte WiFi-gegevens uit Git, hubtokenbeheer, Zod-validatie, structured logging, alert-idempotentie en de fysieke beveiliging van de DMZ.
