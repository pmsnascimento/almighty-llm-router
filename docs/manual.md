# Almighty LLM Router manual

Português: [manual.pt.md](manual.pt.md). Summary and download: [README](../README.md).

## Install

1. Download `almighty-llm-router-windows-x86_64.zip` and `SHA256SUMS` from the [latest release](https://github.com/pmsnascimento/almighty-llm-router/releases/latest); compare the SHA-256 of the zip with the line in `SHA256SUMS`.
2. Unpack and run `.\install.ps1` in PowerShell. It installs per user, without administrator rights, and starts with Windows (`-Autostart:$false` leaves that off).
3. Uninstall with `.\install.ps1 -Uninstall`; it asks whether to keep the settings and data (kept by default).
4. Update by the **Update** button on About, or by running the installer of the new release.

The programs are signed with a self-signed certificate: Windows does not trust it and shows an unknown publisher.

## First steps

1. Open the tray icon: the management page opens at `http://127.0.0.1:8790/admin`.
2. **Configuration > Setup wizard** adds the keys of the chosen services, free and paid. Every key is tested.
3. Point any OpenAI-compatible tool to `http://localhost:8790/v1` with model `auto`.
4. **Status** shows the requests: clients on the right, providers on the left.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="screenshots/en/status-dark.png">
  <img src="screenshots/en/status.png" alt="Status page">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="screenshots/en/configuration-dark.png">
  <img src="screenshots/en/configuration.png" alt="Configuration page">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="screenshots/en/setup-dark.png">
  <img src="screenshots/en/setup.png" alt="Setup wizard">
</picture>


## Pages

| Page | What it does |
|---|---|
| Status | Diagram of requests, clients, router, providers and endpoints, with counts for a chosen period |
| Chat | Tries a model, pool or Automatic; conversation tabs, search, attached files, dictation |
| Configuration | Setup wizard, keys, own providers, model catalogues |
| Providers | State of every provider and key; add, test, order, switch off or delete keys |
| Pools | Ordered lines of model and key |
| Endpoints | A port where a pool answers |
| Clients | Who is connected or sent requests |
| History | Every request and how it ended; a line opens prompt and answer |
| Settings | Options of the app, access keys, language, tray icon |
| Monitoring | CPU, memory, disk and disk I/O, logs, state of keys and endpoints |
| About | Version, licence, updates, language, report a problem |

## Keys

**Providers > Add key** takes one or several keys (one per line, or a `.env` file), finds the provider from the key when it can, and tests each. Keys are kept in the Windows Credential Manager. Only names and the last four characters are shown. Another key store can be chosen at install with `-KeyLauncher <script>`, `-KeyList '<snippet>'` and `-KeySet '<snippet>'`: a script that hands the keys to the service, a snippet that prints the names the store holds and one that stores a typed key.

The first key of a provider is used until the provider refuses it, then the next. A rate limit pauses a key for the time the provider says, a spent daily quota until 00:00 UTC, and a rejected key or no credit for a day. With every key paused, the request moves to the next line. Pauses survive a restart.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="screenshots/en/providers-dark.png">
  <img src="screenshots/en/providers.png" alt="Providers page">
</picture>


## Pools and endpoints

A **pool** is an ordered list of lines, each a model and a key. The same keys can be in a different order per model, a line can be switched off, and a pool takes free models only, paid only, or free first and then paid. Lines are dragged (or moved with the keyboard). A pool name can be asked for as `model` on the main port.

An **endpoint** is a port where one pool answers, with its own name and instructions added to every chat. Ready-made endpoints exist per kind of work; an endpoint with no usable model (no key) is not shown. Ports listen on `127.0.0.1` and ask for the same client token as the main port.

| Endpoint | Port |
|---|---|
| Text, Vision | 8801, 8802 |
| Embeddings | 8803 |
| Multimodal, Think, Code, Fast | 8804 to 8807 |
| Long context, Tools | 8808, 8809 |
| Speech to text, Text to speech, Rerank | 8810 to 8812 |
| OCR, Decision | 8819, 8820 |

Vectors of different embedding models cannot be compared, so an embeddings endpoint has one model and one size.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="screenshots/en/pools-dark.png">
  <img src="screenshots/en/pools.png" alt="Pools page">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="screenshots/en/pool-editor-dark.png">
  <img src="screenshots/en/pool-editor.png" alt="Editing a pool">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="screenshots/en/endpoints-dark.png">
  <img src="screenshots/en/endpoints.png" alt="Endpoints page">
</picture>


## Failures

A call that fails or answers with nothing moves to the next line; a streamed answer cannot switch after its first token. When nothing can serve the request the answer is `503` with `Retry-After`. `GET /health` shows the queue and the providers.

## Chat

The Chat page sends to Automatic, to a pool or to one model. Conversations are tabs, with rename, emoji and search. After the first message the same model is asked for a short title (can be switched off in Settings). Images go to models that see them; text, code, Office and zip files are sent as text; PDF goes to OpenAI, OpenRouter and Gemini models. The microphone menu chooses who writes dictated text: the router's pool, a Whisper model in the browser (optional download) or the speech service of the browser.

**Conversations and attached files are stored as files in `data/chats`, with the message text, unencrypted.** Deleting a conversation removes them; Settings has a size limit, a number of days to keep and an export.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="screenshots/en/chat-dark.png">
  <img src="screenshots/en/chat.png" alt="Chat page">
</picture>


## Tray icon

The dot shows the state: green working, yellow some providers paused, red all paused, grey stopped. A click opens the management page; a right click opens the menu (state, open, start or stop the service, settings, quit).

![Tray icon states](screenshots/en/tray-states.png)

## Updates

**About > Updates** shows the current version and the last check. The check runs at start and every 24 h while **Automatic check** is on (default), and **Check now** runs it at once. It only reads the latest release from api.github.com; it never installs by itself.

**Update** downloads the release, checks its SHA-256 against `SHA256SUMS` and the signing certificate, runs the installer and restarts the router; it is refused while requests are being answered, only moves forward, and restores the previous version if the new one does not start. **Force update** reinstalls the current version. Updates can only be installed from the computer that runs the router.

No account is needed. A GitHub token already present on the computer (environment or Credential Manager) is sent only to api.github.com and, if the host refuses it, the request is repeated once without it.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="screenshots/en/about-dark.png">
  <img src="screenshots/en/about.png" alt="About page">
</picture>


## Add a language

English and European Portuguese are included. A new language needs no rebuild:

1. **About > Export English** saves the English file.
2. Fill in `_code` (for example `fr` or `de-AT`) and `_name` (the name shown in the list), then translate the texts. Placeholders such as `{version}` stay as they are.
3. **Import language** checks the file (a JSON object with the keys of the English one, up to 1 MB) and keeps it in `locales/` in the config folder. Texts that are missing fall back to English.

Translations can be sent through Issues, to be included in a next version.

## Monitoring and limits

Monitoring draws CPU, memory, disk and disk I/O with history, opens the log folder and copies diagnostic information; log level, size, number of files and retention are set there. At most 512 connections per port and 1000 queued requests are accepted (then `429`); a request body has a time limit to arrive (`408`).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="screenshots/en/monitoring-dark.png">
  <img src="screenshots/en/monitoring.png" alt="Monitoring page">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="screenshots/en/history-dark.png">
  <img src="screenshots/en/history.png" alt="History page">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="screenshots/en/clients-dark.png">
  <img src="screenshots/en/clients.png" alt="Clients page">
</picture>


## Privacy and data

- Nothing is collected or sent without an explicit click: no telemetry, no background upload. The only scheduled request is the update check, which can be switched off.
- **Report a problem** (About) shows exactly what would leave, with paths, names, addresses, hosts and keys removed. It saves a zip, copies the text or opens a new issue; sending directly is off until allowed.
- `data/queue.db` keeps the history: one line per request for 7 days and, unless switched off, the prompt and answer, unencrypted, up to 7 days and 50 MB, with keys and tokens removed first. The folder should be protected.
- Prompts go to the providers in the pools. Many free tiers may keep them or use them for training.
- The router listens on `127.0.0.1`. Before listening on the network a client token must be set; the service refuses to start otherwise.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="screenshots/en/settings-dark.png">
  <img src="screenshots/en/settings.png" alt="Settings page">
</picture>


## Licence

Free for personal use. Commercial use, copying and reverse engineering are not allowed. See [LICENSE](../LICENSE).
