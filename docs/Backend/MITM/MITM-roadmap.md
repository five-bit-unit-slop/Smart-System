# MITM - roadmap

**Status:** 2026-12-12.

## Klaar

- Worker op Cloudflare Workers met Node.js HTTP-compatibiliteit.
- Hyperdrive naar TiDB en D1-binding.
- Registratie met activatiecode, login en sessies.
- Hubregistratie met hubtoken, maximaal 3 actieve hubs per gebruiker.
- Device- en sensor-onboarding via `POST /api/provision-device` en `POST /api/update-device`.
- Sensordata ontvangen met validatie, transacties en deduplicatie van metingen.
- Sensordata lezen per hub en device.
- DMZ-client met SQLite-queue en forwarding naar de Worker.
- Feature flags, 64 KB bodylimiet en globale rate limiting.
- Wachtwoorden met scrypt en tokens met SHA-256 gehasht.

## Open

**Onboarding en clients**

- Device-scoped credentials voor de Pico W.
- Lokaal protocol van de Pico W naar de DMZ; UDP vervangen.
- DMZ-authenticatie van de Pico W en een lokaal `/alarm`-endpoint.
- Tkinter-koppeling met de API.

**Hub- en sessiebeheer**

- Hubs lijsten, intrekken en roteren.
- Verval en intrekking van hubtokens.
- Tokenrefresh en intrekking van gebruikerssessies.

**Data en validatie**

- `request_id` als UUID genereren en valideren.
- Idempotente alerts.
- Range checks op sensorwaarden.
- Zod-schema's voor alle endpoints.

**Beveiliging en opschoning**

- CORS en security headers.
- Strengere rate limiting voor loginpogingen.
- Least-privilege databasegebruiker.
- Dubbele hubtokenhash uit TiDB verwijderen.
- Legacy `users` en `gateways.owner_user_id` uit TiDB verwijderen.

**Observability**

- Structured logging, metrics en alerting.
- End-to-end test Pico W -> DMZ -> Worker -> TiDB.
