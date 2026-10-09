# Troubleshooting

## Why TCP, and not UDP?

`eud_handler`'s `--udp` mode is broken in the OTS version this plugin targets: `EudHandler.handle()` unconditionally calls `self.request.recv()`, but `socketserver`'s UDP request objects are a `(data, socket)` tuple, not a connected socket — every UDP datagram crashes the handler with `'tuple' object has no attribute 'recv'` before it ever reaches `handle_cot()`/`publish_cot()`. This plugin therefore speaks CoT over a persistent **TCP** connection to `EudServer` (`OTS_TCP_STREAMING_PORT`, default `8088`) instead, and reuses a single long-lived socket across events — `eud_handler` treats each TCP connection as one persistent EUD, and reconnecting on every message would tear it down and publish a spurious disconnect CoT each time.

## SOS alerts silently not appearing in OTS

If Duck SOS events never show up in OTS's Alerts UI, check that an `EUD` row exists for `meshbeacon-<duck_id>`. `Alert.sender_uid` is a `NOT NULL` foreign key into `euds.uid`; without a matching row, `cot_parser.parse_alert()` raises an uncaught `IntegrityError` and the alert (and any `CoT`/`Point` rows for the same uid) silently fails to insert. `_ensure_eud()` should register this automatically the first time any event for that Duck arrives — if it's still missing, check the plugin's logs for `"failed to register EUD"` around the time the SOS was sent.

## Chat messages decrypt fine but never appear anywhere in OTS

`cot_parser.parse_point()` returns `None` for events with no `<point>` (or one at exactly `0,0`), and `parse_geochat()` then tries to insert a `GeoChat` row with a `NULL` `point_id` — a `NOT NULL`/`IntegrityError` that's swallowed with no logging. This means a GeoChat CoT **must** carry a real, non-zero `<point>` even though it's a chat message, not a location report. `_build_geochat_cot()` always includes the Duck's current `lat`/`lon` for exactly this reason — if you're extending chat handling, don't drop the point to "simplify" the event.

## Bridge stays inert / nothing is being decrypted

Check `GET /api/meshbeacon/info`'s `configured`/`connected` fields first:

- `configured: false` — one or more of `OTS_MESHBEACON_PRIVATE_KEY`/`OTS_MESHBEACON_PUBLIC_KEY`/`OTS_MESHBEACON_PEER_PUBLIC_KEY` is missing or malformed (public keys must be exactly 64 hex characters). Re-run `python -m ots_meshbeacon_bridge.keygen` and re-check both sides' `.env`/environment for typos or a stale/mismatched public key pasted on either end.
- `configured: true, connected: false` — the plugin can't reach `OTS_MESHBEACON_MQTT_HOST`/`_PORT`, or MeshBeacon's broker rejected the connection (credentials, network/firewall). Check the plugin's logs for `"MQTT connect failed, rc=..."`.
- `configured: true, connected: true`, but events never decrypt — the two sides' public keys are likely swapped or mismatched (e.g. this plugin's own public key was pasted into `OTS_MESHBEACON_PEER_PUBLIC_KEY` instead of MeshBeacon's). The AEAD tag fails to verify silently (`decrypt_event()` returns `None`) rather than raising, by design — see [Encryption](Encryption#failure-behavior).

## Plugin "About" tab is blank in the OTS UI

`load_metadata()` deliberately fills every key the OTS UI's About tab reads (`author`, `license`, `project_url`, etc.) with an empty value when real package metadata isn't available, rather than omitting them. The UI's own unguarded array iteration over some of these fields (e.g. `project_url.forEach(...)`) throws and blanks the whole page if a key is missing entirely — only the `?.` on the top-level `about` object is guarded, not the rest of the chain. If this ever regresses, check that every key `load_metadata()` sets is still present in the returned dict, even as `""`/`[]`.

## iTAK's private 1:1 chat doesn't actually transmit

An operator reply typed into a direct/private chat with a Duck's contact in iTAK shows as "sent" in iTAK's own local chat UI, but no GeoChat CoT ever reaches OTS at all — confirmed by tailing OTS's raw `eud_handler_ssl.log`/`eud_handler_tcp.log` (which log every byte received, before any parsing) across a private-DM send and finding only the client's routine position pings (`a-f-G-U-C`), never a `b-t-f` event. Broadcasts to "All Chat Rooms" from the same iTAK client transmit reliably. This is a client-side iTAK limitation — nothing server-side (OTS core, this plugin, or MeshBeacon) ever receives the message, so there's no bridge-side bug to fix.

To confirm whether this is specific to iTAK (vs. a general private-chat issue), try a 1:1 DM between two real human ATAK/WinTAK/iTAK users with no Duck involved; if that also silently fails to transmit, it's a more general TAK-client issue rather than something specific to how this plugin represents a Duck as an EUD.

As a workaround, `_on_geochat_message()` also relays a broadcast message in "All Chat Rooms" that starts with `@<duck_id>` (see [Architecture](Architecture), step 7) — this doesn't depend on iTAK's private-chat transmission path at all, since broadcasts are confirmed to transmit reliably.
