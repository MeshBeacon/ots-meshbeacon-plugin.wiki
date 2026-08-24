# Architecture

## Data flow

```mermaid
flowchart LR
    D[LoRa devices] --> G[ClusterDuck / MamaDuck gateway]
    G -->|hub/event| B[MeshBeacon's Mosquitto broker]
    B --> W[MeshBeacon mqtt-worker]
    W -->|PublishOpenTakEvent, encrypted| B
    B -->|hub/opentak/event| P[MeshBeaconPlugin]
    P -->|CoT over TCP| EUD[OTS eud_handler / EudServer]
    EUD --> OTS[(OpenTAKServer DB)]
    P -->|hub/opentak/command, encrypted| B
    B --> W
    W -->|ProcessOpenTakCommand| B
    B -->|hub/command| G
```

1. **MeshBeacon → plugin.** `MeshBeaconPlugin` (`plugin.py`) is a `paho-mqtt` client that connects to MeshBeacon's own Mosquitto broker (`OTS_MESHBEACON_MQTT_HOST`/`_PORT`) and subscribes to `OTS_MESHBEACON_EVENT_TOPIC` (default `hub/opentak/event`).
2. **Decrypt.** Each message is a JSON envelope `{"v": 1, "data": "<base64>"}`; `OpenTakCrypto.decrypt_event()` (`crypto.py`) recovers the plaintext JSON telemetry record. Malformed envelopes, bad JSON, and failed AEAD verification are logged and dropped — never raised.
3. **Register the EUD.** `_ensure_eud()` inserts a minimal `EUD` row (`uid = "meshbeacon-<duck_id>"`) if one doesn't already exist. This is required because real ATAK/WinTAK/iTAK clients get an EUD row created by `eud_handler`'s TCP/SSL connection handshake, but Ducks arrive as a raw CoT stream with no equivalent handshake — without it, `cot_parser.parse_alert()`'s `Alert.sender_uid` foreign key raises an uncaught `IntegrityError` and SOS alerts silently fail to save.
4. **Build CoT.** `_build_cot()` constructs an `<event>` XML element (type `a-f-G-U-C`, "friendly ground unit") from the decrypted fields — see [field mapping](#telemetry-field-mapping) below.
5. **Deliver over TCP.** `_send_cot()` sends the serialized XML to OTS's own CoT ingest pipeline over a persistent TCP connection to `eud_handler`'s plain-TCP listener (`OTS_TCP_STREAMING_PORT`, default `8088`) — **not** UDP. See [Troubleshooting](Troubleshooting#why-tcp-and-not-udp).
6. **GeoChat.** If the decrypted record has `chat: true` (a genuine field-device message — free text from the companion phone app, or a canned "Roger" from triple-clicking the physical button — never routine telemetry), `_build_geochat_cot()` additionally sends a second CoT event (type `b-t-f`) that appears as a real ATAK GeoChat entry in "All Chat Rooms", not just marker remarks.
7. **Commands back to the mesh.** The plugin's Flask blueprint (`blueprint.py`) exposes `POST /api/meshbeacon/command` (admin-only). `MeshBeaconPlugin.send_command()` encrypts `{duck_id, message}` with `OpenTakCrypto.encrypt_command()` and publishes it to `OTS_MESHBEACON_COMMAND_TOPIC` (default `hub/opentak/command`). MeshBeacon's `mqtt-worker` decrypts it (`ProcessOpenTakCommand`) and relays it to the Duck over its existing authenticated mesh-command channel.

## Telemetry field mapping

| MeshBeacon JSON field | CoT element/attribute | Notes |
| --- | --- | --- |
| `lat` / `lon` | `<point lat=".." lon="..">` | Required — events without both are dropped entirely (nothing to plot) |
| `altitude` (metres) | `<point hae="...">` | `"9999999.0"` sentinel when absent (CoT's "unknown" convention) |
| `speed` (km/h) | `<track speed="...">` | Converted to m/s (`/ 3.6`) — CoT's `<track speed>` is m/s |
| `heading` (degrees) | `<track course="...">` | |
| `battery` (percent) | `<status battery="...">` | Omitted entirely when absent (no `<status>` element) |
| `rssi` / `snr` | `<meshbeacon rssi="..." snr="...">` | Vendor extension element — no standard CoT field exists for radio link quality; harmless to clients that don't recognize it, same idiom as OTS's own Meshtastic controller |
| `duck_id` | `uid` (`meshbeacon-<duck_id>`), `<contact callsign>` | Used as both the marker's unique ID suffix and its on-screen label |
| `message` | `<remarks>` | Always attached when non-empty, regardless of `chat` |
| `sos` | `<emergency alert="true" type="MeshBeacon SOS">` | Turns into an OTS Alert via `cot_parser.parse_alert()` |
| `sos_cancel` | `<emergency cancel="true">` | Mutually exclusive with `sos` on the same event; closes the matching Alert's `cancel_time` instead of leaving it open forever |
| `chat` + `message` | Separate `b-t-f` GeoChat event | Only when `chat` is true — see step 6 above |

Fields not present in a given telemetry record fall back to CoT's `"9999999.0"` "unknown" sentinel (`altitude`, `speed`, `heading`) or are omitted (`battery`, `rssi`/`snr`).
