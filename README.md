# Home Assistant Config

Notes, plans, and helper YAML for a Home Assistant Green setup (`homeassistant.local`), plus the OpenCode MCP configuration used to work on it.

## Contents

| File | Description |
|---|---|
| `ha-recovery-plan.md` | Recovery notes: HA wouldn't boot; root cause was the data partition label (`hassos-data` renamed to `hassos-data-old`), fixed with `e2label`. Includes current disk layout. |
| `native-spotify-resume.yaml` | Native Spotify resume on Sonos: latches the phone's Spotify session into `input_text` helpers, then transfers playback to Sonos via Spotify Connect. Also contains a `rest_command` stub for full-album resume. |
| `plan-device-to-entity.md` | Plan for replacing `device_id` with `entity_id` targets in light automations/scripts, including the device → entity mapping table. |
| `plan-mood-routing.md` | Design note on the `mood` field acting as a router in `script.belysning_mood` (deliberate code smell, to be refactored when moods grow). |
| `opencode.example.json` | Example OpenCode config with the Home Assistant MCP server. Copy to `opencode.json` and fill in your own HA URL and long-lived token. |

## Setup

`opencode.json` is **not** committed (it holds your Home Assistant token). To recreate it:

```sh
cp opencode.example.json opencode.json
# then edit opencode.json and set HOMEASSISTANT_URL and HOMEASSISTANT_TOKEN
```

Requires [`uvx`](https://docs.astral.sh/uv/) (`uv`) for the `ha-mcp` server.

## Notes

- No secrets, passwords, or tokens belong in this repo. `.gitignore` excludes `opencode.json`, `secrets.yaml`, databases, logs, and `backups/`.
