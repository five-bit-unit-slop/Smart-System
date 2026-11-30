# Smart Security System

- We hebben met de Pico analoge data van een lichtsensor en een draaiknop via LAN naar een andere computer gestuurd.
- Hiervoor hebben we `socket.sendto` gebruikt om de waardes uit een dictionary te versturen.

## PICO -> MITM

JSON-header:

```json
{
    "version": "1.0",
    "request_id": "x",
    "timestamp": "2024-06-12T12:00:00Z",
    "device": {
        "id": "pico-001"
    },
    "action": "sensor.measurement",
    "payloads": {
        "1": {
            "sensor": "light",
            "value": "x",
            "unit": "raw"
        },
        "2": {
            "sensor": "draaiknop",
            "value": "x",
            "unit": "raw"
        }
    },
    "auth": {
        "token": "abc123"
    }
}
```

## MITM -> PICO

```json
{
    "status": "received"
}
```

*Dit is een voorbeeld uit de eerste LAN-test. De huidige firmware (`PICO/main.py`) stuurt nog steeds via UDP naar `192.168.137.1:8080`, maar dat is de testserver in `PICO/testing/simple_server.py`, niet de DMZ en niet de Worker. De DMZ luistert op HTTP-poort 5000. De Worker verwacht een `Authorization`-header met een hubtoken en leest het `auth.token`-veld uit de payload niet.*

Zie `docs/TI/pico-firmware.md` voor de actuele firmware en protocollen.