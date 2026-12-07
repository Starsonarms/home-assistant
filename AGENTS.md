# AGENTS.md

Guidance for AI agents working in this repository.

## What this repo is

Home Assistant (HA Green) configuration notes, plans, and helper YAML for `homeassistant.local`, plus the OpenCode MCP setup used to work on it. Docs are mostly Swedish; code and comments are mixed English/Swedish.

## Secrets — hard rule

- **NEVER commit secrets, passwords, or tokens.** Nothing sensitive goes to GitHub, ever.
- `opencode.json` holds a Home Assistant long-lived access token and is gitignored. Do not quote its contents into commits, logs, or answers; use `opencode.example.json` as the shared reference.
- Before every commit: check `git status` and scan the staged diff for token/password/secret patterns.
- If a secret is committed by accident, treat it as leaked: rotate the token in Home Assistant, then clean history.

## Working with Home Assistant

- Prefer `entity_id` over `device_id` in automations/scripts (see `plan-device-to-entity.md`).
- Use the HA MCP tools (via `uvx ha-mcp`) to read/edit live config, and consult the HA best-practices skill before writing automations.
- Validate YAML before deploying:
  `python -c "import yaml,sys; yaml.safe_load(open(sys.argv[1]))" file.yaml`
- Never hand-edit `.storage/` or databases — they are gitignored and unsafe to touch.
- Follow the dashboard/script conventions described in `plan-mood-routing.md`.

## Backups before changes

Before changing anything in Home Assistant (automations, scripts, scenes, dashboards, helpers) via the MCP tools:

1. Read the current config and save it to `backups/<domain>/<name>-<YYYY-MM-DD>-<reason>.<ext>` (e.g. `backups/automations/lights-2026-12-07-before-retry.json`).
2. Commit the snapshot: `snapshot: <what> before <change>`.
3. Make the change in Home Assistant.
4. Commit the result: `change: <description>`.

Scan every snapshot for secrets before committing — some automations embed API keys in headers or URLs. Redact or skip anything sensitive.

## Repo conventions

- Commit messages: short imperative summary ("Add README", "Fix e2label note").
- Plans/design notes are markdown with a Datum/Status header (see existing files).
- Match the language of the file you are editing: Swedish docs stay Swedish.
