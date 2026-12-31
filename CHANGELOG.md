# Changelog

## 0.9.4
- Release files carry no build-machine paths. The installer and the program no longer know the old 0.9.2 key option.
- The updater accepts the pinned signing certificate and one reserve certificate (SHA-256 of the certificate bytes); an unreadable signature is refused. The reserve certificate is accepted only; releases are signed with the current one.
- Child programs start from absolute system paths (Windows PowerShell, Explorer, PowerShell 7 found only in absolute PATH entries), never by a bare name; a missing one is a refusal. Key programs (`op`, `bw`, `exec://`) are resolved the same way: an absolute path, or a name found in absolute PATH entries only; a relative path is refused and logged by name. The key command has a 30 s limit.
- The licence title names the app: "Almighty LLM Router - Licence".
- The key list command is read with a time and size limit and its processes end with it; failures of the Windows job calls are logged.

## 0.9.3
- Licence: free for personal use; no commercial use, copying or reverse engineering. Translation files may be made and shared. The About page links the LICENSE text.
- Key source is a general setting. Windows install takes `-KeyLauncher`, `-KeyList` and `-KeySet`
  (the launcher script that hands the keys to the service, a snippet that prints the names the store holds, and one that
  stores a typed key); the tray takes `--key-launcher`, `--key-list` and `--key-set`. The default name of the client key
  variable is now `ALR_CLIENT_TOKEN` (an existing config keeps the name it has).
- A launcher is only asked for key names its source holds: a missing name is logged as a warning and skipped, and the
  service starts. Without `--key-list` the launcher is not used (logged), instead of being given every name.
- A config without `client_token_env` keeps the old default name (`ALMIGHTY_ROUTER_TOKEN`), so no existing config stops
  asking for a token; the shipped example, so a new install, uses `ALR_CLIENT_TOKEN`. A service that would listen beyond this
  machine with no token set now refuses to start, with a message.
- Update check and download: a stored token that the release host refuses (an actual 401 or 403, not a network error) is dropped
  once and the request is repeated without it, as a public repository needs none; the log says so and nothing loops.
- Access keys: a renewed end date (or a changed list) applies at once, without a restart. A request with a key that has ended
  gets a clear 401 (`code: token_expired`, the key's name and end date, never its value), a rate-limited log line, and
  Settings lists the keys by name with their state.
- A request with a video only goes to models that can watch one (the Gemini lines); Gemini also takes a video or a PDF
  given as a `video_url` or `file` part. New free pool `free-image` (Cloudflare FLUX, called by its own path).
- Settings, "Default models": adds the models and pools of the shipped list that an installed configuration lacks, after showing what will be added. Also `--merge-defaults [--dry-run]` on the command line. Nothing is removed or reordered, a dated copy of the file is kept first, and a second run changes nothing.
- The GitHub workflows are removed; releases are built locally with `scripts/release.ps1`.
- Messages-style, OpenAI Responses and the Ollama API are accepted as inputs (streaming and tools included) and use the
  same pools and keys.
- Speech to text at Gemini and Cloudflare, rerank at Cloudflare, and a chat with audio only goes to models that hear.
- More free embeddings in the built-in list (Gemini embedding-2, Cohere, Cloudflare qwen3, Jina); Mistral is no longer a free provider.
- Microphone menu (right click, long press or menu key): choose the microphone and who writes the text: the router's pool, a
  Whisper model in this browser (opt-in download, live text, can be deleted) or the browser's own speech service.

## 0.9.2
- Tray menu: the dot beside the state shows its colour (it was grey).
- A refused request (401, 404, 405...) no longer resets the connection when it carries a body: the client gets the
  answer instead of an "aborted connection" error.
- The page's files are asked again at every start (ETag, 304 while unchanged): an update no longer shows an old style sheet
  next to a new script.
- Dictation: a transcription with no text moves to the next model; every case of hearing nothing says so; Settings has
  "Paid models for dictation" (off: free list only).
- Message box: Send, Dictate and Attach in a column inside the box; a line of the sound level while it listens.

## 0.9.1
- An answer with no text, call or audio (reasoning alone included) moves to the next model, streaming too.
- Settings: "Accept network connections" switch (off unless chosen).
- Banner, diagram and update texts no longer cut off.
- The open Status page uses much less CPU while requests are running.
- Status: a provider or endpoint in the diagram opens its own page; the tiles count the chosen period; the endpoints,
  with the router's own address among them, use the whole width.
- A Configuration page brings together the setup wizard, keys, own providers and the model catalogues.
- Pools are collapsible sections, one open at a time; pools and endpoints carry tags explained on hover.
- Clients: filters, search, order, the models used; requests of the router's Chat page are marked.
- Model catalogues: models.dev, LiteLLM and OpenRouter can be chosen, with an automatic update that is off by default.
- Switches are 40 x 20; the installer prints the licence.

## 0.9.0
- The management page never asks for a key on the router's own machine.
- About links to the other apps instead of listing them.
- Under 200 MB of free disk, prompts, answers and resource history are not written and Status says so; a failed write
  answers its request with 503; a damaged queue database is set aside; installing and updating ask the app to stop first.
- Quit, restart and Windows shutdown let requests in progress finish for 3 s, then answer them with 503 and Retry-After;
  an internal error ends only its own request.
- Signed Windows programs; an update is installed only if its checksum and signer match.
- Tray: it stays responsive while the service starts or stops; one start or stop at a time.
- Programs and release archives are named `almighty-llm-router`; installing removes the files with the old name.
- One layout for every page: same buttons, cards and forms; the state comes first on Status.
- Own OpenAI-compatible providers can be added from the Providers page.
- Linux: install, uninstall and archive; the service runs as a systemd user unit.
- Shipped free pools, one per type, the most capable model first; free text pools try text-only models first.
- Speech through Gemini, with European Portuguese voices first in the free speech pool.
- The public model list can be fetched on request, to see retired, unlisted and new free models.
- History draws requests, usual and slowest times, stages, tokens and errors over time, by model, endpoint, client or pool.
- Chat and History show where the time of each request went.
- Access keys for use only or for managing the router, each with an optional end date.
- Fair turns between clients, limits per client and for memory, shared worker threads and fewer disk writes.
- Pools: ordered lines of model and key, each with its own order and switch. They replace the model lists of routes and endpoints; older configuration files are converted with a backup.
- Menu in a left rail: Status, Chat, Providers, Pools, Endpoints, Clients, History, then Settings, Monitoring and About.
- History lists every request and how it ended; a line opens the prompt and the answer, kept unencrypted on this machine with their own switch, period, size limit and clear button.
- Clients lists who is connected or sent requests, by program and address.
- Status over the whole width: labelled counts, providers, router and endpoints, a legend; line width by share of requests, colour by failures, a period picker.
- Setup wizard inline, step by step, with check boxes.
- Chat: dictation into the message box, or from a recording where the browser gives no microphone.
- Endpoints hold a name, port, pool, instructions and whether to start; queue and timing limits moved to Settings.
- Chat: conversations as tabs kept as files by the router, automatic titles, history and search, attached files, model or pool picker, collapsible answer details.
- Provider tiles of one size.
- Tray icon drawn as the routing glyph with a state dot; the tooltip has the name and the state only.
- Chat: Markdown and code blocks with a copy button, a list of conversations with search and rename, and who is answering shown from the first word.
- One drop-down component for every list; tiles use the width of the window.
- Endpoints: pay-as-you-go only setups, paid models only by choice, models added by id, instructions for every chat, OCR and Decision presets.
- Tray: one click or a double click opens the page once, a menu with only the state (with a colour dot), Open, start or stop, and Quit, and Quit waits until every process has ended, also stopping a service that was already running.
- One OpenAI-compatible address in front of several providers, with several keys each.
- Endpoints by kind (text, vision, multimodal, reasoning, code, speech, rerank, embeddings and more).
- Status, Settings, Monitoring and About laid out the same way as in every app of the suite.
- One chart for resource use, with the same ranges, colours and series selection.
- Language can be imported, and the English reference file exported.
- Updates only move forward, check that the app starts again and restore it if not, and wait while requests are being answered.
- The tray icon and monitoring can each be switched off.
- Settings can be exported and imported.
- Report a problem: a redacted preview, saved as a zip, copied or opened as an issue; direct sending is off by default.
- Nothing is collected or sent without an explicit click; model lists are no longer read on a timer.
- The Chat tab shows, for each answer, what answered it, how long it took and the tokens.
- A client that leaves cancels its request; slow bodies, queue, connections, answers and history are bounded.
- A listening port is held exclusively, and a busy one at start is retried and logged.
- One modal for confirmations, and editors that take the whole view with a guard for unsaved changes.
- The theme also applies to the tray menu and the chart frame.
- A corrupt configuration file is restored from its backup, and a stopped service is started again.
- A new Windows install starts with Windows; uninstalling asks whether to remove settings and data.
- Language files carry their code and name; a report takes a log range and attached files; About lists the other apps of the developer.
- The Status tab shows the flow of requests as a diagram.
