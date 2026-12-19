# Refrena Forward-Logging Witness Log

This public repository publishes the cryptographic witness commitments for **Refrena** prospective forward-logging boards (starting with Stage 3C `S0` statistical floor board `refrena_s0_v1`).

## What is published here

For each board under `boards/<board_name>/`:

- `board_roster.json` — the frozen board metadata (50 tracked symbols, venue routing, and SHA-256 bindings for runner, environment, config, model bundle, grid, and code).
- `chain_heads.jsonl` — append-only log of exported SHA-256 chain heads:
  - one **startup** head published immediately after the first verified non-gap hourly seal of an epoch;
  - **daily `00:00 UTC`** heads published once per UTC day thereafter.
- `latest_chain_head.json` — the most recently exported chain head record.

No forecasts, model weights, proprietary code, or private data are stored here — only public cryptographic commitments (`entry_sha256`, `epoch`, `seq`, `origin_ms`, `sealed_at_ms`, and `witness_state`).

## Independent verification

Each hourly forecast batch is sealed locally into an append-only hash chain (`v2` canonical JSON, `SHA-256(prev_entry_sha256 + "|" + canonical_json)`) and independently timestamped via RFC 3161 (`http://timestamp.digicert.com` primary, `https://freetsa.org/tsr` fallback). Publishing the startup and daily chain heads here provides a second, publicly auditable witness that prevents retroactive editing or cherry-picking of sealed prospective predictions.
