# AGENTS.md

## Repository purpose
This repository provides a **Docker‑Compose** definition for a minimal LLM stack consisting of:

* **llamacpp** – a GPU‑accelerated LLaMA server built with `llama.cpp`.
* **litellm** – an LLM‑gateway that forwards requests to `llamacpp` and exposes a standard OpenAI API.

The stack is intentionally lightweight; there is no application code in the repo, only the configuration that runs the services.

## Quick start
```sh
# 1. Copy the example environment file if you want to set the keys locally
cp .env.template .env

# 2. Create a local directory for the model cache if it doesn't exist
mkdir -p ~/ai/models

# 3. Bring up the stack (detached mode)
docker compose up -d
```

### Ports
| Service | Port exposed | Purpose |
|-----------|--------------|----------|
| `llamacpp` | `11434` | Model inference API (`/v1/*`).
| `litellm`  | `4000`  | LLM‑gateway API (OpenAI compatible).

### Access
`curl http://localhost:4000/v1/chat/completions -H 'Authorization: Bearer <LITELLM_MASTER_KEY>'`

## Environment variables
| Variable | Used by | Notes |
|----------|----------|-------|
| `LITELLM_MASTER_KEY` | `litellm` | Required to authenticate API calls. |
| `DATABASE_URL` | optional DB backing `litellm`. | Not used in this minimal config. |
| `OPENCODE_API_KEY` | `litellm` | Optional integration with OpenCode. |
| `CONTEXT7_API_KEY` | `litellm` | Optional integration. |

`llamacpp` does **not** read environment variables from the `.env` file – all its options are hard‑coded in `docker-compose.yaml`. If you need to change a setting (e.g. context size, number of GPU layers), edit the `docker-compose.yaml` entry for `llamacpp`.

## Service details
### `llamacpp`
* **Image**: `ghcr.io/ggml-org/llama.cpp:server-vulkan`
* **GPU**: requires Vulkan support, `/dev/kfd` and `/dev/dri` devices, and `video` group.  Make sure Docker can access your GPU.
* **Volume**: `~/ai/models:/data` – store your model binaries here.  The container expects this path to exist.
* **Ports**: `11434:11434` – the default OpenAI API port.
* **Environment**: Several `LLAMA_ARG_*` variables control the inference runtime.  These are not changeable via `.env`.

### `litellm`
* **Image**: `ghcr.io/berriai/litellm:1.86.0`
* **Configuration**: `/app/config.yaml` is mapped from `./litellm-config.yaml`.  Change model list or MCP settings here.
* **Environment**: `STORE_MODEL_IN_DB`, `DATABASE_URL`, `OPENCODE_API_KEY`, etc.  All are read from the `.env` file.
* **Command**: `--config /app/config.yaml` – tells litellm to use the provided config.
* **Dependencies**: `depends_on: llamacpp` ensures the LLM server is started first.

## Common pitfalls
* **Missing model cache** – If `~/ai/models` does not exist, `llamacpp` will fail to start.  Create the directory or adjust the volume mapping.
* **GPU access** – On systems without Vulkan or proper Docker GPU support, `llamacpp` will not launch.  Verify Docker can access the GPU devices (`/dev/kfd`, `/dev/dri`).
* **Environment file missing** – Without `.env`, `litellm` will not have a master key and will refuse API calls.  Ensure `.env` exists and contains the required keys.
* **Port conflicts** – If `11434` or `4000` are already in use, the container will not start.  Either stop the conflicting process or change the ports in `docker-compose.yaml`.
* **Updating configuration** – After editing `litellm-config.yaml`, you must restart the `litellm` container to pick up changes.

## Extending the stack
1. **Add a new model** – Append a new entry under `model_list` in `litellm-config.yaml`.  For example:
   ```yaml
   - model_name: my-custom-model
     litellm_params:
       model: openai/gpt-3.5-turbo
       api_base: http://llamacpp:11434/v1
   ```
   Then restart `litellm`.
2. **Add a new MCP server** – Append under `mcp_servers`.

## No tests or code
This repository contains *no* test suite or source code.  All behaviour is governed by the Docker configuration and the external `litellm-config.yaml`.  Any changes to runtime behaviour must be made via those configuration files.

---

**Note**: The content above is derived from the Docker‑Compose and environment files in the repository.  If any of the assumptions change (e.g., new services added), revisit these notes.
