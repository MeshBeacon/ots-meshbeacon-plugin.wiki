# ots-meshbeacon-plugin

An [OpenTAKServer](https://github.com/brian7704/OpenTAKServer) plugin that bridges [MeshBeacon](https://github.com/MeshBeacon/meshbeacon) Duck telemetry into OpenTAKServer as CoT events, and relays operator commands back to the mesh — all over an encrypted, authenticated MQTT link. It runs **inside** OpenTAKServer's own process (as an OTS plugin), not as a separate standalone service.

## Pages

* [Architecture](Architecture) — how telemetry/commands flow end to end, and how each MeshBeacon field maps onto a CoT event
* [Configuration](Configuration) — environment variables, keypair generation, and enabling the plugin
* [Encryption](Encryption) — the X25519/HKDF/ChaCha20-Poly1305 construction shared with MeshBeacon's `OpenTakCryptoService`
* [Troubleshooting](Troubleshooting) — known gotchas and how they're handled

## Relationship to MeshBeacon's other TAK integrations

MeshBeacon ships two independent, mutually-exclusive-in-purpose ways to get Duck positions into TAK-family software:

| | [TAK CoT Bridge](https://github.com/MeshBeacon/meshbeacon/wiki/TAK-Bridge) | ots-meshbeacon-bridge (this project) |
| --- | --- | --- |
| Runs as | Standalone service, own `docker-compose.yml` | Plugin loaded inside OpenTAKServer |
| Transport | Plain CoT XML over UDP multicast | Encrypted JSON over MQTT, decrypted and converted to CoT locally |
| Encryption | None | X25519 ECDH → HKDF-SHA256 → ChaCha20-Poly1305 IETF, per-message AEAD |
| Commands back to mesh | No (one-way, telemetry only) | Yes, via `/api/meshbeacon/command` |
| SOS handling | N/A (position only) | `<emergency>` alert/cancel, wired into OTS's Alerts table |
| Chat | N/A | Genuine field-device messages become real ATAK GeoChat entries; operator replies (1:1 DM, or `@duck_id` in "All Chat Rooms" for clients like iTAK where private DMs don't transmit) are relayed back to the mesh |

See MeshBeacon's [OpenTAK Bridge](https://github.com/MeshBeacon/meshbeacon/wiki/OpenTAK-Bridge) wiki page for the matching server-side (MeshBeacon) setup and configuration reference.
