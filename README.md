# Headroom — Setup & Usage

Headroom is a context compression proxy for LLM applications. It sits between your AI agent and the LLM provider, compressing tool outputs, logs, and context by 60–95% before they hit the model — with no change in answer quality.

## Installation

The `headroom` CLI requires the **Python** package (not npm):

```bash
# Install pipx if not already installed
brew install pipx

# Install headroom-ai (with Python 3.14 ABI compatibility flag required on macOS)
PYO3_USE_ABI3_FORWARD_COMPATIBILITY=1 pipx install "headroom-ai[all]"
```

> **Note:** The npm package `headroom-ai` is a TypeScript SDK only — it does not include the CLI.

Verify installation:

```bash
headroom --help
```

## Starting the Proxy

The proxy downloads the ModernBERT tokenizer model from HuggingFace on **first launch** (~500 MB). This takes ~20 seconds. Subsequent starts are fast.

```bash
# Start in foreground
headroom proxy --port 8787

# Start in background (persistent)
nohup headroom proxy --port 8787 > /tmp/headroom.log 2>&1 &
echo $! > /tmp/headroom.pid
```

Wait ~20 seconds for it to be ready, then verify:

```bash
curl -s http://localhost:8787/health
```

Expected response includes `"status":"healthy","ready":true`.

## Wrapping Claude Code

Because the proxy takes ~20 seconds to start, you must start it first and wait before running `headroom wrap claude`:

```bash
# Step 1: start proxy in background
nohup headroom proxy --port 8787 > /tmp/headroom.log 2>&1 &

# Step 2: wait for it to be ready
sleep 20

# Step 3: wrap Claude Code
headroom wrap claude
```

This registers Headroom hooks and MCP tools into Claude Code so that all future `claude` invocations are automatically compressed.

## Using Claude Through the Proxy

If `headroom wrap claude` completed successfully, just run `claude` normally — it routes through the proxy automatically.

If you prefer to route manually (e.g. for a one-off session):

```bash
ANTHROPIC_BASE_URL=http://127.0.0.1:8787 claude
```

## Checking Compression Savings

```bash
# Real-time stats
curl -s http://localhost:8787/stats

# Performance summary
headroom perf

# Proxy health
curl -s http://localhost:8787/health
```

## Stopping the Proxy

```bash
pkill -f "headroom proxy"
# or
kill $(cat /tmp/headroom.pid)
```

## Useful Endpoints

| Endpoint | Description |
|---|---|
| `GET /health` | Aggregate health + readiness |
| `GET /livez` | Process liveness |
| `GET /readyz` | Traffic readiness |
| `GET /stats` | Token savings & compression stats |
| `GET /stats-history` | Durable history across sessions |
| `GET /metrics` | Prometheus metrics |

## Other Supported Agents

```bash
headroom wrap codex      # OpenAI Codex CLI
headroom wrap cursor     # Cursor
headroom wrap aider      # Aider
headroom wrap copilot    # GitHub Copilot CLI
```

## Troubleshooting

### `headroom wrap claude` fails with "Proxy failed to start within 45 seconds"

The proxy is slow to start on first run (downloads ~500 MB model). Start the proxy manually first and wait 20 seconds before running `wrap`:

```bash
nohup headroom proxy --port 8787 > /tmp/headroom.log 2>&1 & sleep 20 && headroom wrap claude
```

### `headroom: command not found`

The CLI comes from the Python package, not npm. Run:

```bash
PYO3_USE_ABI3_FORWARD_COMPATIBILITY=1 pipx install "headroom-ai[all]"
```

### Build fails with "Python 3.14 is newer than PyO3's maximum supported version (3.13)"

Set the forward-compatibility flag before installing:

```bash
PYO3_USE_ABI3_FORWARD_COMPATIBILITY=1 pipx install "headroom-ai[all]"
```
