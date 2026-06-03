# AI‑Control

## What is this?
A lightweight Docker‑Compose stack that runs a GPU‑accelerated LLaMA server (`llamacpp`) and a LLM‑gateway (`litellm`) that forwards requests to the server and exposes an OpenAI‑compatible API. Models placed in `~/ai/models` are automatically detected by litellm when `check_provider_endpoint: True` is set.

## Quick start
```sh
# 1. Copy the example env file if you want to set keys locally
cp .env.template .env

# 2. Create a directory for the model cache (required by llamacpp)
mkdir -p ~/ai/models

# 3. Bring up the services (detached mode)
docker compose up -d
```

### Ports
| Service | Port | Purpose |
|---------|-------|-----------|
| llamacpp | 11434 | Model inference API (`/v1/*`) |
| litellm  | 4000  | LLM‑gateway API (OpenAI compatible) |

### API call example
```sh
curl http://localhost:4000/v1/chat/completions \
  -H "Authorization: Bearer <LITELLM_MASTER_KEY>"
```

## Environment variables

| Variable | Used by | Notes |
|----------|---------|-------|
| `LITELLM_MASTER_KEY` | litellm | Required for API authentication |
| `DATABASE_URL` | optional DB for litellm | Not used in the minimal config |
| `OPENCODE_API_KEY` | litellm | Optional integration |
| `CONTEXT7_API_KEY` | litellm | Optional integration |

> **NOTE**: `llamacpp` does **not** read `.env`; its settings are hard‑coded in `docker‑compose.yaml`.

## Common pitfalls
* **Missing model cache** – create `~/ai/models` or change the volume mapping.
* **GPU access** – ensure Docker can access Vulkan and `/dev/kfd`, `/dev/dri`.
* **Missing `.env`** – `litellm` will refuse API calls without a master key.
* **Port conflicts** – stop processes that use 11434 or 4000 or change the ports.
* **Config changes** – after editing `litellm-config.yaml` restart `litellm`.

## Extending the stack
* **Add a model** – append a `model_list` entry in `litellm‑config.yaml`.
* **Add an MCP server** – append to `mcp_servers` in the same file.

## No tests
This repository contains only configuration.  Behaviour is governed by Docker and `litellm-config.yaml`.
