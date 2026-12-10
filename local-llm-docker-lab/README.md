# Local LLM and Docker Integration Lab

## Overview

Installed and ran a Qwen3 model locally on macOS with Ollama, then configured Open WebUI in Docker Desktop to provide a browser interface to the model service.

## Components

| Component | Purpose |
| --- | --- |
| macOS and Terminal | Host environment and command-line setup |
| Ollama | Local model runtime |
| Qwen3 | Model used for response testing |
| Docker Desktop | Container environment for Open WebUI |
| Open WebUI | Browser interface connected to Ollama |

## Configuration and verification

### 1. Run the model locally

Installed and ran the model through Ollama in Terminal. Submitted a test prompt and confirmed that the model generated a response.

![Ollama downloading and running the model in Terminal](screenshots/ollama-model-test.png)

### 2. Connect Open WebUI to the host model service

Verified that Ollama was running before configuring the container in Docker Desktop.

| Setting | Value shown in the configuration |
| --- | --- |
| Container name | `open-webui` |
| Host port | `3000` |
| Container port | `8080` |
| Data storage destination | `/app/backend/data` |
| Environment variable | `OLLAMA_BASE_URL` |
| Model service address | `http://host.docker.internal:11434` |

Mapped host port 3000 to container port 8080, configured persistent storage for the application data directory, and set the service address so the container could reach Ollama on the macOS host.

![Docker Desktop container configuration showing ports, storage, and the Ollama service address](screenshots/docker-container-settings.png)

### 3. Verify the complete connection

Opened `http://localhost:3000` in the browser. Confirmed that Open WebUI could access the Qwen3 model and generate a response through the interface.

![Open WebUI displaying the Qwen3 model and a generated response](screenshots/open-webui-response.png)

## Troubleshooting note: reasoning display

The model continued producing visible reasoning after an attempt to use a no-think setting. Changed how reasoning was displayed so it could be hidden or collapsed in the interface. This changed the presentation; it did not establish that reasoning computation was disabled or that response speed improved.

## Outcome

A working browser interface connected a Docker-hosted application to a model service running on the macOS host. The project demonstrates software configuration, port mapping, persistent storage setup, container-to-host connectivity, and checking the result at each stage.
