# Hermes Connector Hub

A local, self-hosted connector layer that lets [Hermes Agent](https://github.com) talk to free AI model tiers through OpenAI-compatible bridges — with a live status dashboard, automatic quota-aware fallback, and zero runtime dependencies (Python stdlib only).

> Educational / personal-use tool. All providers are third-party free tiers; you must comply with their terms. No keys or credentials are included in this repository.

## What it does

```
Hermes Agent
   │
   ├── cline-free        → http://127.0.0.1:8378/v1   (Cline CLI)
   ├── opencode-free     → http://127.0.0.1:8377/v1   (OpenCode CLI)
   ├── antigravity-free  → http://127.0.0.1:8379/v1   (Antigravity `agy` CLI)
   ├── gemini-1/2/3      → http://127.0.0.1:8380/k1|k2|k3/v1  (one Google API key per group)
   ├── nvidia-1/2/3      → http://127.0.0.1:8382/k1|k2|k3/v1  (one NVIDIA key per group)
   ├── openrouter-free   → http://127.0.0.1:8383/v1   (OpenRouter :free models, native pass-through)
   ├── nous-free         → http://127.0.0.1:8384/v1   (Hermes Nous Portal free models via your login)
   └── auto-free         → http://127.0.0.1:8399/auto/v1  (smart combo router)
                                  │
                    Connector Hub dashboard/API :8399
```

- **7 bridges** wrap local CLIs and free-tier APIs as OpenAI-compatible chat endpoints.
- **One key per provider group:** each API key gets its own Hermes provider (`gemini-1/2/3`, `nvidia-1/2/3`). The bridge routes by URL path — `/k1/v1` uses the first key, `/k2/v1` the second, and plain `/v1` fans out across all of them. Usage stays isolated per key.
- **Connector Hub** registers providers, probes every free model, writes working models into Hermes config (main **and every profile**), and serves the dashboard at `http://127.0.0.1:8399/`.
- **Auto Combo** is a virtual provider whose failover chain is **derived from live state** on every write — retired or quota-blocked models drop out automatically, so the chain can never point at a dead model. One request, automatic fallback.
- **Routing brain ("think before acting"):** adaptive scoring by success rate, EWMA latency, and failure streak; circuit-breaker cooldown after 3 consecutive failures; selectable strategies `adaptive` / `fastest` / `priority` / `round_robin` via the dashboard or `POST /api/routing`. TCP preflight skips dead bridges instantly; cached routing state avoids a disk read per request.
- **Bridge watchdog:** checks each bridge port every 60s and auto-restarts dead ones via the existing autostart wrappers (with 180s restart-storm protection).
- **Status truth:** `working` / `quota` / `failing` badges reflect real upstream responses. Quota-limited models are kept as "Retry Later" and never auto-deleted. The global `model:` default is never touched.

## Features

- One-click **Test all models** (parallel probing, account-limit fast-skip).
- Live dashboard with totals, per-model errors, combo chain visualization, per-model token-limit column, a `#` serial column that matches the model list, and catalog refresh timestamp.
- **Desktop-ready config:** provider blocks are written to the main `config.yaml` **and** every `profiles/*/config.yaml` (the Desktop app reads the active profile, and the active profile can flip between runs). Each model gets a pinned `context_length` so Hermes skips its slow context probe, and the mapping key stays the raw provider/model id.
- Automatic background reconcile every 30 min (`CONNECTOR_AUTO_REFRESH_MIN`) — adds new upstream models, retires vanished ones.
- Bearer-key enforcement on every bridge; keys stored in Hermes `.env`, never in config or repo.
- OAuth (RFC 8628 device flow) and token-store providers supported.
- Logon autostart via HKCU Run + hidden launcher (no admin required).

## Requirements

- Windows (tested), Python 3.10+ (3.14 recommended).
- Hermes Agent with a `config.yaml` and `.env`.
- Free-tier CLIs installed and authenticated: `cline`, `opencode`, and/or `agy` (Antigravity CLI at `~/.gemini/bin/agy.exe`).

## Install

1. Copy `connector/` and `bridges/` into your Hermes home:
   ```
   %LOCALAPPDATA%\hermes\connector\connector.py
   %LOCALAPPDATA%\hermes\cline-bridge\proxy\proxy.py
   %LOCALAPPDATA%\hermes\opencode-bridge\proxy\proxy.py
   %LOCALAPPDATA%\hermes\antigravity-bridge\proxy\proxy.py
   ```
2. Generate bearer keys into Hermes `.env`:
   ```
   CLINE_BRIDGE_PROXY_KEY=<random>
   OPENCODE_BRIDGE_PROXY_KEY=<random>
   ANTI_GRAVITY_BRIDGE_PROXY_KEY=<random>
   GEMINI_BRIDGE_PROXY_KEY=<random>
   NVIDIA_BRIDGE_PROXY_KEY=<random>
   OPENROUTER_BRIDGE_PROXY_KEY=<random>
   NOUS_BRIDGE_PROXY_KEY=<random>
   GOOGLE_API_KEY=<your Google AI Studio key>    # key #1
   GOOGLE_API_KEY_2=<your second key>           # optional: own provider group
   GOOGLE_API_KEY_3=<your third key>            # optional: own provider group
   NVIDIA_API_KEY=<your NVIDIA key>             # key #1
   NVIDIA_API_KEY_2=<your second key>           # optional: own provider group
   NVIDIA_API_KEY_3=<your third key>            # optional: own provider group
   ```
3. Register providers and probe:
   ```
   hermes-connectors.cmd seed
   hermes-connectors.cmd refresh-models
   hermes-connectors.cmd test --all
   hermes-connectors.cmd sync
   ```
4. Start the hub: `hermes-connectors.cmd serve`, open `http://127.0.0.1:8399/`.
5. Optional autostart: `hermes-connectors.cmd autostart --on`.

The bundled `install.ps1` automates steps 1–5 (run it from your Hermes home).

## Usage

```powershell
# dashboard
http://127.0.0.1:8399/

# CLI
hermes-connectors.cmd status
hermes-connectors.cmd test cline-free --all
hermes-connectors.cmd retry opencode/big-pickle
hermes-connectors.cmd refresh-models
hermes-connectors.cmd sync          # re-render every provider into the main config + all profiles
hermes-connectors.cmd autostart --status

# routing brain
#   dashboard: "Routing brain" panel -> click a strategy
curl -X POST http://127.0.0.1:8399/api/routing -H "content-type: application/json" -d "{\"strategy\":\"fastest\"}"
curl http://127.0.0.1:8399/api/routing

# use a specific provider in Hermes (does not change the global default)
hermes -z "hello" --provider cline-free -m cline-free/nemotron-3.5-super-vl
hermes -z "hello" --provider gemini-1 -m gemini-3.5-flash-lite
hermes -z "hello" --provider nvidia-1 -m minimaxai/minimax-m3.1-flash
hermes -z "hello" --provider nous-free -m nous/upstage/solar-mini-4-5:free
hermes -z "hello" --provider antigravity-free -m gemini-4-hydrogen-low

# use the auto combo
hermes -z "hello" --provider auto-free -m auto
```

## What gets written into Hermes

Only the `providers:` section is touched — the global `model:` default is never modified. For every provider the connector writes the same block into `config.yaml` **and** each `profiles/<name>/config.yaml`:

```yaml
providers:
  gemini-1:
    name: Gemini Free #1
    api: http://127.0.0.1:8380/k1/v1      # /k1 -> GOOGLE_API_KEY, /k2 -> _2, /k3 -> _3
    key_env: GEMINI_BRIDGE_PROXY_KEY
    context_length: 1048576              # pinned: Hermes skips its slow context probe
    model: gemini-3.5-flash-lite         # explicit default, never "first alphabetically"
    discover_models: false
    models:
      gemini-3.5-flash-lite:             # mapping key = RAW model id (Hermes routes by key)
        label: "5 · gemini-3.5-flash-lite"   # serial label, matches the dashboard's # column
        context_length: 1048576
```

- The mapping **key** stays the raw provider/model id; metadata lives in the value.
- `context_length` is written per model (and per entry) so Hermes does not probe the provider for a context window on every start — the probe stalled `session.create` for ~30 s and tripped the gateway websocket.
- The default model is explicit per provider (`default_model` in the seed), so a provider never falls back to a retired or quota-blocked model just because it sorts first.

## Configuration knobs (Hermes `.env`)

| Variable | Default | Meaning |
|---|---|---|
| `CONNECTOR_PROBE_CONCURRENCY` | `4` | Parallel probes per API provider (CLI bridges capped at 1) |
| `CONNECTOR_PROBE_TIMEOUT` | `120` | Client probe timeout seconds (keep > bridge timeout) |
| `CONNECTOR_PROBE_COOLDOWN_H` | `6` | Hours before a sentinel re-probe |
| `CONNECTOR_AUTO_REFRESH_MIN` | `30` | Background catalog reconcile interval |
| `CONNECTOR_WATCHDOG_SEC` | `60` | Health-check interval for auto-restarting dead bridges |
| `COMBO_ATTEMPT_TIMEOUT` | `35` | Per-model attempt timeout inside the combo router |
| `CLINE_BRIDGE_PROXY_TIMEOUT` | `90` | Cline CLI subprocess timeout |
| `ANTI_GRAVITY_BRIDGE_PROXY_TIMEOUT` | `110` | agy subprocess timeout |

## Project layout

```
connector/connector.py                hub core: state, probes, sync, auto-combo, dashboard, API
bridges/cline-bridge/proxy/proxy.py   Cline CLI bridge (8378)
bridges/opencode-bridge/proxy/proxy.py  OpenCode CLI bridge (8377)
bridges/antigravity-bridge/proxy/proxy.py  agy CLI bridge (8379)
bridges/gemini-bridge/proxy/proxy.py       Google Gemini API bridge (8380)
bridges/nvidia-bridge/proxy/proxy.py       NVIDIA NIM bridge (8382)
bridges/openrouter-bridge/proxy/proxy.py   OpenRouter free-model bridge (8383)
bridges/nous-bridge/proxy/proxy.py         Nous Portal free bridge (8384)
scripts/run-hidden.vbs                hidden launcher for autostart
tests/smoke_test.ps1                  syntax + connectivity verification
install.ps1                           installer helper
```

## Tests

```powershell
powershell -ExecutionPolicy Bypass -File tests\smoke_test.ps1
```

The smoke test compiles every Python source file and checks each local endpoint's `/health` (if services are running). It never contacts upstream model providers.

## License

MIT — see [LICENSE](LICENSE).
