<p align="center"><img src="assets/logo.svg" alt="In-House AI" width="88" height="88"></p>

<h1 align="center">In-House AI</h1>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/github/license/razajahangir/inhouse-ai" alt="License: MIT"></a>
  <a href="https://github.com/razajahangir/inhouse-ai/commits/main"><img src="https://img.shields.io/github/last-commit/razajahangir/inhouse-ai" alt="Last commit"></a>
  <a href="https://github.com/razajahangir/inhouse-ai/stargazers"><img src="https://img.shields.io/github/stars/razajahangir/inhouse-ai" alt="GitHub stars"></a>
  <a href="docker-compose.yaml"><img src="https://img.shields.io/badge/Docker%20Compose-v2-2496ED?logo=docker&logoColor=white" alt="Docker Compose v2"></a>
</p>

<p align="center"><b>Private AI for your documents.</b><br>Runs on your hardware. Nothing leaves it.</p>

<p align="center">
  <a href="https://inhouse-ai.razajahangir.dev">Website</a> ·
  <a href="docs/setup.md">Setup guide</a> ·
  <a href="docs/benchmarks.md">Benchmarks</a> ·
  <a href="docs/customize.md">Customize</a>
</p>

<p align="center"><img src="assets/architecture.svg" alt="Browser to Tailscale, Cloudflare Tunnel or this machine only, then Open WebUI, LiteLLM, Ollama or vLLM, with Postgres alongside, all on the private Docker network in-house-net." width="880"></p>

## Your own ChatGPT-style assistant

Multi-user chat, local language models, and answers from your own documents, with citations.
One Docker Compose file, built on established open-source projects. No AI provider ever sees
your prompts or your files.

```bash
curl -fsSL https://inhouse-ai.razajahangir.dev/install.sh | bash
```

Needs Docker with Compose v2, git and openssl. The script asks how you want to reach it
(Tailscale, Cloudflare or this machine only) and which model server to use, then starts the
stack. Open `http://localhost:3000` and create the first account; it becomes the admin.
Prefer to do it by hand? See the [setup guide](docs/setup.md).

## How a question is answered

<p align="center"><img src="assets/rag.svg" alt="Ask in the browser; Open WebUI embeds the question through LiteLLM and Ollama, searches pgvector in Postgres, generates an answer from the best passages, and returns it with citations." width="880"></p>

## Private by design

- **Local inference.** The model, embeddings and document search all run on your machine.
- **Local storage.** Users, chats and vectors live in your own Postgres. Weights stay on your disk.
- **Closed doors.** No inbound ports. Remote access is by Tailscale or an identity-checked Cloudflare Tunnel, both optional.
- **Isolated knowledge.** Every user's documents are separate from everyone else's.
- **Plain logging.** LiteLLM records each call's model, tokens and timing in your own Postgres. Prompts and answers are not stored unless you switch that on. [Tracing with LiteLLM](docs/customize.md#tracing-with-litellm)

## Scales with you

<p align="center"><img src="assets/scale.svg" alt="Open WebUI talks to LiteLLM, which routes to Ollama on small machines or vLLM on GPU servers." width="880"></p>

Start on a CPU-only laptop. Move to a GPU server by changing one line in the gateway. Nothing
else changes. [Measure your own hardware](docs/benchmarks.md).
See [how context length affects writing speed on a 4 GB GPU](docs/benchmarks.md#context-length-vs-writing-speed-4-gb-gpu).

## Built from

| | |
|---|---|
| **Open WebUI** | Chat, users, knowledge bases, built-in RAG |
| **LiteLLM** | One gateway, swappable model backends |
| **Ollama** | Local models, replaced by vLLM on larger hardware |
| **Postgres + pgvector** | App data and vector search |
| **Tailscale · Cloudflare** | Private remote access, your choice |

## Learn more

[Setup guide](docs/setup.md) · [Benchmarks](docs/benchmarks.md) · [Customize and scale](docs/customize.md) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md)

Want it deployed on your hardware or tailored to your tools?
[LinkedIn](https://www.linkedin.com/in/raza-jahangir) · [Upwork](https://www.upwork.com/freelancers/developerraza)

<sub>MIT licensed. Each component keeps its own licence. See [third-party software](docs/customize.md#third-party-software).</sub>
