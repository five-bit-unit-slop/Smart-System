# Cloudflare D1 - identiteit en toegang

## Database: `smart-system-identity`

**Binding:** `smart_system_identity` (geconfigureerd in `wrangler.jsonc`)
**Status:** actief. Registratie, login, sessievalidatie en hub-authenticatie gebruiken deze database.

D1 is de bron van waarheid voor gebruikers, sessies en hubcredentials. TiDB bevat in het doelschema geen gebruikers meer.

- Gebruikerssessies: een uur geldig. Er is nog geen limiet op het aantal sessies per gebruiker.
- Hubtokens: langlevend. De kolom `expires_at` bestaat, maar wordt bij uitgifte niet gevuld en bij validatie niet gecontroleerd.
- Een gebruiker heeft maximaal 3 actieve hubs.
- Tokens hebben het formaat `5bus_u_<64 hex>` (gebruiker) of `5bus_h_<64 hex>` (hub) en worden alleen als SHA-256-hash opgeslagen.
- De ruwe token verlaat de Worker eenmalig bij login of hubregistratie.

### Tabellen

| Tabel | Doel |
|-------|------|
| `Users` | Gebruikersaccounts en wachtwoordhashes |
| `UserSessions` | Sessietokens met vervaltijd en intrekking |
| `GatewayCredentials` | Hubtokens, eigenaar (`owner_user_id`), vervaltijd (nog niet gebruikt) en intrekking |
| `ActivationCodes` | Eenmalige registratiecodes |

### `Users`

| Kolom | Type | Constraints |
|-------|------|-------------|
| `ID` | TEXT | PRIMARY KEY |
| `username` | TEXT | NOT NULL, UNIQUE |
| `password_hash` | TEXT | NOT NULL |
| `created_at` | TEXT | NOT NULL, DEFAULT CURRENT_TIMESTAMP |
| `is_active` | INTEGER | NOT NULL, DEFAULT 1, CHECK(0,1) |

### `UserSessions`

| Kolom | Type | Constraints |
|-------|------|-------------|
| `ID` | TEXT | PRIMARY KEY |
| `user_id` | TEXT | NOT NULL, FK naar `Users(ID)`, ON DELETE CASCADE |
| `token_hash` | TEXT | NOT NULL, UNIQUE |
| `created_at` | TEXT | NOT NULL, DEFAULT CURRENT_TIMESTAMP |
| `expires_at` | TEXT | NOT NULL |
| `is_revoked` | INTEGER | NOT NULL, DEFAULT 0, CHECK(0,1) |

### `GatewayCredentials`

| Kolom | Type | Constraints |
|-------|------|-------------|
| `gateway_id` | TEXT | PRIMARY KEY |
| `owner_user_id` | TEXT | NOT NULL, FK naar `Users(ID)`, ON DELETE CASCADE |
| `token_hash` | TEXT | NOT NULL, UNIQUE |
| `created_at` | TEXT | NOT NULL, DEFAULT CURRENT_TIMESTAMP |
| `last_seen_at` | TEXT | NULL |
| `expires_at` | TEXT | NULL; nog niet gebruikt |
| `is_active` | INTEGER | NOT NULL, DEFAULT 1, CHECK(0,1) |
| `is_revoked` | INTEGER | NOT NULL, DEFAULT 0, CHECK(0,1) |

### `ActivationCodes`

| Kolom | Type | Constraints |
|-------|------|-------------|
| `ID` | TEXT | PRIMARY KEY |
| `code` | TEXT | NOT NULL, UNIQUE, formaat `XXXX-XXXX-XXXX` |
| `created_at` | TEXT | NOT NULL, DEFAULT CURRENT_TIMESTAMP |
| `used_at` | TEXT | NULL; gevuld bij registratie |
| `is_active` | INTEGER | NOT NULL, DEFAULT 1, CHECK(0,1) |

Een code is geldig zolang `used_at IS NULL` en `is_active = 1`. Registratie zet `used_at` op de huidige UTC-tijd en `is_active = 0`, in dezelfde D1-batch als het aanmaken van de gebruiker.

### Bestanden

- `0002_identity_schema.sql`: basis-identiteitsschema.
- `0001_initial.sql`: verouderd, alleen ter referentie.
- De beveiligingsmigraties (`ActivationCodes`, `UserSessions.is_revoked`, `GatewayCredentials.expires_at` en `is_revoked`) zijn op 2026-12-04 remote toegepast. De migratiebestanden zijn daarna uit de `MITM-server`-repository verwijderd.

---

## Wachtwoordhashes

De Worker gebruikt `@better-auth/utils/password`. Op Cloudflare Workers gebruikt die bibliotheek `node:crypto.scrypt` met deze parameters:

| Parameter | Waarde |
|-----------|--------|
| `N` | 16384 |
| `r` | 16 |
| `p` | 1 |
| `dkLen` | 64 |
| Salt | 16 willekeurige bytes |
| Opslagformaat | `<salt-hex>:<key-hex>` |

Argon2id is op Workers mogelijk via een WebAssembly-implementatie, bijvoorbeeld `hash-wasm`. De huidige code gebruikt dat niet. De keuze voor scrypt is gemaakt omdat het native beschikbaar is via `node:crypto` en geen WASM-laag nodig heeft. De CPU- en geheugenkosten moeten nog worden gemeten binnen de Workers-limieten.

---

## Koppeling met TiDB

D1 en TiDB zijn aparte databases. Er is geen SQL foreign key tussen beide.

- `GatewayCredentials.gateway_id` in D1 moet gelijk zijn aan `gateways.id` in TiDB.
- De Worker controleert de koppeling bij gateway-acties.
- `GatewayCredentials.owner_user_id` bepaalt welke gebruiker de gateway bezit.
- Hubtokens worden alleen als SHA-256-hash opgeslagen.
- `GatewayCredentials.last_seen_at` wordt op dit moment niet bijgewerkt. De Worker werkt alleen `gateways.last_seen_at` in TiDB bij.
- `/api/get-data` vereist een expliciete `gateway_id` en controleert in D1 dat de gateway bij de gebruiker hoort en actief is. Meerdere gateways per gebruiker worden ondersteund, tot de limiet van 3 actieve exemplaren.
- `/api/provision-device` en `/api/update-device` gebruiken een hubtoken. De Worker leest `gateway_id` uit `GatewayCredentials` en maakt of wijzigt alleen devices en sensors onder die hub in TiDB.

---

## Migraties

```bash
# Basis-identiteitsschema toepassen (mist de latere beveiligingskolommen en ActivationCodes)
wrangler d1 execute smart-system-identity --file=0002_identity_schema.sql --remote

# Controleren welke tabellen aanwezig zijn
wrangler d1 execute smart-system-identity --remote --command "SELECT name FROM sqlite_master WHERE type='table' ORDER BY name;"
```

De remote database bevat op dit moment `Users`, `UserSessions`, `GatewayCredentials`, `ActivationCodes` en de interne tabel `_cf_KV`. Het basisbestand `0002_identity_schema.sql` is niet bijgewerkt met de later toegepaste beveiligingskolommen en `ActivationCodes`; gebruik de remote database als bron van waarheid.
