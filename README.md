Português: [README.pt.md](README.pt.md)

<p align="center"><img src="docs/assets/logo.svg" width="96" alt="Almighty LLM Router logo"></p>

# Almighty LLM Router

**One local address for all model providers, with automatic fallback.**

An OpenAI-compatible server on the computer that tries the chosen models in order until one answers.

Windows 10/11 · No account, no cloud · No telemetry

## Screenshots

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/en/status-dark.png">
  <img src="docs/screenshots/en/status.png" alt="Status page">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/en/chat-dark.png">
  <img src="docs/screenshots/en/chat.png" alt="Chat page">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/en/pool-editor-dark.png">
  <img src="docs/screenshots/en/pool-editor.png" alt="Editing a pool">
</picture>

## What it solves

Every provider has its own address, key, limits and bad days. A free tier runs out at noon, an answer comes back empty, a key hits a rate limit, and the tools stop. The router keeps one address for all of them and moves on to the next model by itself.

## How it works

1. **One address.** Any OpenAI-compatible tool points to `http://localhost:8790/v1`.
2. **Pools.** Each pool is an ordered list of models and keys: free first, paid when chosen, own hardware when there is one.
3. **Fallback.** A failure or an empty answer moves the request to the next line.
4. **Memory.** Limits, pauses and daily quotas of every key are tracked; requests wait in a queue saved on disk.

## Features

- **Endpoints and pools.** A port per kind of work (text, vision, embeddings, speech, rerank, code...), each answered by a pool.
- **No empty answers.** An answer without text, tool call or audio counts as a failure.
- **Many APIs.** Chat, embeddings, rerank, moderation, image, speech, transcription, realtime voice and passthrough.
- **Several keys per provider,** used in turn, with a state per key.
- **Management page.** Status diagram, chat, history, monitoring; light and dark theme.
- **One small program.** Windows tray app, per-user installer, no runtime to install.

## Privacy and data

- Runs on the computer, listening on `127.0.0.1`; a client token is required before listening on the network.
- Requests go to the providers set in the pools. Free tiers may keep them: personal or confidential data should not be sent.
- Keys stay in the Windows Credential Manager and only names are shown. Conversations and history are stored on the computer, unencrypted.
- Besides the providers, the only connection is the update check to api.github.com (no account, no cookies). It never installs by itself: **Update** (About) verifies the SHA-256 and the signing certificate first. Off: **About > Updates > Automatic check**.

## Languages

English and European Portuguese are included. Anyone can add another without rebuilding: **About > Export English**, translate, **Import language**. See [Add a language](docs/manual.md#add-a-language).

## Get it

- Download `almighty-llm-router-windows-x86_64.zip` and `SHA256SUMS` from the [latest release](https://github.com/pmsnascimento/almighty-llm-router/releases/latest), unpack and run `.\install.ps1`. Per user, no administrator rights.
- Open the tray icon, run the setup wizard, then point a tool to `http://localhost:8790/v1` with model `auto`.
- Manual: [English](docs/manual.md) · [Português](docs/manual.pt.md)

## Licence

Free for personal use. Commercial use, copying and reverse engineering are not allowed. See [LICENSE](LICENSE).

## Technical details

Rust · single program · SQLite queue · HTTP/1.1 · rustls · OpenAI-compatible API · Windows tray
