# Configuration

## Environment variables

| Variable | Description | Default |
| --- | --- | --- |
| `OTS_MESHBEACON_PRIVATE_KEY` | This plugin's X25519 private key, base64 — from `python -m ots_meshbeacon_bridge.keygen` | *(required)* |
| `OTS_MESHBEACON_PUBLIC_KEY` | This plugin's X25519 public key, hex — from `keygen`; paste into MeshBeacon's `OPENTAK_SERVER_PUBLIC_KEY` | *(required)* |
| `OTS_MESHBEACON_PEER_PUBLIC_KEY` | MeshBeacon's `OPENTAK_BRIDGE_PUBLIC_KEY`, from `php artisan opentak:keygen` | *(required)* |
| `OTS_MESHBEACON_MQTT_HOST` | Hostname/IP of MeshBeacon's Mosquitto broker | `127.0.0.1` |
| `OTS_MESHBEACON_MQTT_PORT` | MQTT broker port | `1883` |
| `OTS_MESHBEACON_MQTT_USERNAME` / `OTS_MESHBEACON_MQTT_PASSWORD` | Optional, if the broker requires auth | unset |
| `OTS_MESHBEACON_EVENT_TOPIC` | Topic the plugin subscribes to for encrypted telemetry | `hub/opentak/event` |
| `OTS_MESHBEACON_COMMAND_TOPIC` | Topic the plugin publishes encrypted commands to | `hub/opentak/command` |
| `OTS_MESHBEACON_COT_TARGET_HOST` | Destination host for CoT-over-TCP delivery; only needed if `eud_handler`'s TCP listener runs in a different container/host | `127.0.0.1` |

`OTS_MESHBEACON_COT_TARGET_HOST` is paired with OTS's own `OTS_TCP_STREAMING_PORT` config value (default `8088`, `eud_handler`'s plain-TCP listener) — the plugin reads the port from OTS's Flask app config, not a separate env var.

All three key variables are required — `is_configured()` returns `False` and the plugin stays inert (no MQTT client started) if any are missing. See [Encryption](Encryption).

## Setup steps

1. Generate this side's keypair:

   ```bash
   python -m ots_meshbeacon_bridge.keygen
   ```

2. Set the environment variables above for OTS (e.g. in the systemd unit's `Environment=` lines, or wherever OTS's other `OTS_*` variables are configured).
3. Paste this plugin's printed public key into MeshBeacon's `OPENTAK_SERVER_PUBLIC_KEY`, set `OPENTAK_BRIDGE_ENABLED=true` in MeshBeacon's `.env`, and restart its `app`/`mqtt-worker`/`queue-worker` services.
4. Install this package into OTS's Python environment:

   ```bash
   pip install .   # from this repo's directory
   ```

   — or add it to OTS's `pyproject.toml` dependencies.
5. Enable the plugin from OTS's plugin manager UI.

See MeshBeacon's [OpenTAK Bridge](https://github.com/MeshBeacon/meshbeacon/wiki/OpenTAK-Bridge) wiki page for the matching server-side setup and its own configuration reference.

## Admin API

| Route | Method | Auth | Purpose |
| --- | --- | --- | --- |
| `/api/meshbeacon/info` | `GET` | any authenticated user | Plugin status: public key, topics, `configured`/`connected` booleans |
| `/api/meshbeacon/command` | `POST` | `administrator` role | Send `{"duck_id": "...", "message": "..."}` back to the mesh; `503` if the bridge isn't connected/configured |
