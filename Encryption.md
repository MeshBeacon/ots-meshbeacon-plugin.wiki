# Encryption

`crypto.py`'s `OpenTakCrypto` mirrors MeshBeacon's `App\Services\OpenTakCryptoService` (PHP) bit-for-bit, so ciphertext produced by one side decrypts cleanly on the other. This is a **separate, independent** channel from MeshBeacon's Duck↔OpenDMS `DuckCryptoService` — different keypair, different HKDF info string — so a compromise of one does not affect the other.

## Construction

- **Key agreement**: raw X25519 ECDH (`cryptography`'s `X25519PrivateKey.exchange()` / PHP's `sodium_crypto_scalarmult`).
- **Key derivation**: HKDF-SHA256 with a fixed info string, `meshbeacon-opentak-bridge`.
- **AEAD**: ChaCha20-Poly1305 IETF, 96-bit random nonce per message.
- **Wire format**: `base64(nonce(12) || ciphertext(N) || tag(16))`.

## Fixed 1:1 peer relationship

Unlike `DuckCryptoService` (one MeshBeacon keypair, many per-Duck public keys learned via trust-on-first-use), this bridge is a **fixed pair**: this plugin generates one static keypair, MeshBeacon generates its own, and each side is configured with the *other's* public key up front. There is no TOFU/identity-announce step — if either side's peer key is wrong or missing, the AEAD tag simply never verifies and messages are silently dropped.

Generate this side's keypair with:

```bash
python -m ots_meshbeacon_bridge.keygen
```

This prints `OTS_MESHBEACON_PRIVATE_KEY` (base64) and `OTS_MESHBEACON_PUBLIC_KEY` (hex) — paste the public key into MeshBeacon's `OPENTAK_SERVER_PUBLIC_KEY`, and paste MeshBeacon's own `OPENTAK_BRIDGE_PUBLIC_KEY` (printed by its `php artisan opentak:keygen`) into this side's `OTS_MESHBEACON_PEER_PUBLIC_KEY`. See [Configuration](Configuration).

## Direction and message-type binding (AAD)

Every ciphertext's AEAD associated data (AAD) is `direction + message_type_byte`:

| Direction constant | Value | Used for |
| --- | --- | --- |
| `DIRECTION_TO_OPENTAK` | `meshbeacon->opentakserver` | Events (MeshBeacon encrypts, this plugin decrypts) |
| `DIRECTION_FROM_OPENTAK` | `opentakserver->meshbeacon` | Commands (this plugin encrypts, MeshBeacon decrypts) |

| Message type constant | Value |
| --- | --- |
| `MSG_TYPE_EVENT` | `0x01` |
| `MSG_TYPE_COMMAND` | `0x02` |

Binding both the direction and the message type into the AAD means a captured event ciphertext can never be replayed back as a command (or vice versa) — the AEAD tag would fail to verify against the wrong AAD even with a valid shared key.

## Failure behavior

`is_configured()` requires all three of `private_key_b64`, `public_key_hex` (64 hex chars), and `peer_public_key_hex` (64 hex chars) to be present; if any are missing, `encrypt_command()`/`decrypt_event()` return `None` immediately rather than raising. `MeshBeaconPlugin.activate()` checks this at startup and stays inert (no MQTT client, no blueprint routes registered beyond `/info`) if the keypair isn't fully configured, logging a warning that points at the `keygen` command.
