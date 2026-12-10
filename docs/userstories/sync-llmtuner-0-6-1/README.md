# Sync site content and screenshots with `llm-tuner` v0.6.1

Sync `llm-tuner-web-site` from `v0.6.0` to the published `llm-tuner` `v0.6.1` release (`npm view llm-tuner version` → `0.6.1`), updating bilingual English/Spanish documentation, version metadata, automated screenshots, and showcase entries.

- **Status**: Complete (2026-12-08)
- **Execution mode**: All stories (approved 2026-12-08)
- **Branching & commits note**: Under `/pumba-projectsetup`, approval creates `feature/sync-llmtuner-0-6-1` and commits this backlog first; under `/sync-llmtuner`, commits/deploys are skipped unless asked. No push or deploy will run without explicit instruction.
- **Verification rule note**: This repository's `AGENTS.md` specifies no automated test project and requires `dotnet build` plus browser smoke checks in both languages (taking precedence over the central automated-test requirement for code stories).

## Confirmed Facts (verified in `../../DeskTop/llmtuner` v0.6.1, commits `d894b74..08daee7`)

- **Published release**: `package.json` version is `0.6.1`, tag `v0.6.1` (`2ded44a`), published on npm as `0.6.1`. Post-tag commits (`2ded44a..08daee7`) only touch `README.md`, `README.es.md`, and project docs.
- **New CLI commands (`src/cli/router.js`, `src/cli/commands/ps.js`, `unload.js`, `engines.js`)**:
  - `/ps` (alias `ps`): lists models currently loaded in memory (VRAM), quantization, and expiration/TTL; supports `--engine <lmstudio|ollama>` and `--json`.
  - `/unload [model]` (alias `unload [model]`): ejects a loaded model from memory to free VRAM; accepts an optional positional model name and `--engine <lmstudio|ollama>`, or opens an interactive selector when omitted.
  - `/engines` (alias `engines`): inspects engine status, version, API URL, and storage paths; interactively lists downloaded models or changes the model storage directory; supports `--engine <lmstudio|ollama>`, `--path <dir>` (defaults engine to `ollama` when `--path` is passed), and `--json`.
  - New CLI option `--path <dir>`: sets the model storage directory with `/engines`.
  - On Linux, changing Ollama's storage path writes `/etc/systemd/system/ollama.service.d/models.conf` (`Environment="OLLAMA_MODELS=<path>"`), adjusts ownership (`chown -R ollama:ollama`), reloads systemd, and restarts `ollama.service` via interactive `sudo` password prompt; in `--json` or non-interactive mode it never prompts and outputs a manual `sudo` command. Paths under `/home/` trigger a permission traversal warning.
- **New Desktop App Engine Management UI (`src/web/public/index.html`, `navigation.js`, `engine-management.js`, `app.js`, `src/i18n/{en,es}.js`)**:
  - Top-level rail navigation tabs: `Tuner`, `Ollama`, `LM Studio` (same labels in EN and ES).
  - Engine dashboard header shows status (`Running` / `Stopped`; ES: `En ejecución` / `Detenido`), version, API URL, and `Refresh` (`Actualizar`). Background polling runs every 5 seconds with in-place DOM updates so filter inputs, storage edits, and open `sudo` forms are not reset.
  - `Models Loaded in Memory` (`Modelos cargados en memoria`): table with `Model` (`Modelo`), `Peak VRAM` (`VRAM pico`), `Details` (`Detalles`), `Expires / TTL` (`Expiración / TTL`), and `Unload` (`Expulsar`).
  - `Installed Models on Disk` (`Modelos instalados en disco`): filterable (`Filter models…` / `Filtrar modelos…`) table with `Size` (`Tamaño`), `Quantization` (`Cuantización`), `Tuned preset` (`Preset ajustado`) badge, and actions: `Quick Load` (`Carga rápida` — uses a saved preset if present, otherwise loads with defaults and shows `Loaded with default settings (no preset saved yet).` / `Cargado con ajustes por defecto (aún sin preset guardado).`), `Tune in Tuner` (`Optimizar en Tuner`), and `Delete` (`Eliminar`, with confirmation).
  - `Model Storage Directory` (`Ruta de almacenamiento de modelos`): view and edit path with `Save Path` (`Guardar ruta`). LM Studio updates `downloadsFolder` in its `settings.json` with backup (no restart required). Ollama on Linux supports an in-UI `sudo` password form (`Apply and Restart Service` / `Aplicar y reiniciar servicio`) or displays the manual `sudo` command.
- **Remote server engine boundaries (`src/web/server.js`)**:
  - Proxied to active remote server: `GET /api/engines/:id/status`, `GET /api/engines/:id/ps`, `POST /api/engines/:id/unload`, `GET /api/engines/:id/models`, `POST /api/engines/:id/load`.
  - Blocked remotely (`403`, `canEdit: false`): `DELETE /api/engines/:id/models` and `POST /api/engines/:id/storage`.
- **Upstream `llm-tuner` notes (for final report, out of scope for this repo)**:
  - `llm-tuner --help` (`src/i18n/en.js`, `es.js`) omits several router-supported flags (`--server`, `--host`, `--port`, `--token`, `--name`, `--apiKey`, `-h`/`--help`, `-v`/`--version`).
  - `src/cli/router.js` parses `/engines storage` into `args.subcommand = 'storage'`, while `src/cli/commands/engines.js` does not read `args.subcommand` (it only checks `args.path` and `interactive`).

---

## US-01 — Sync version metadata and bilingual documentation to `v0.6.1`

As a `llm-tuner` user browsing the website in English or Spanish, I want the site version pill, CLI/desktop/remote command documentation, architecture notes, and repository READMEs to reflect `v0.6.1`, so that I have accurate commands and UI guidance for engine management, VRAM inspection, model unloading, and storage configuration.

**Scope & Exclusions**
- Included: `Layout/MainLayout.razor`, `Services/DocumentationDataService.cs` (`GetCommands()`, `GetDocSections()`), `Pages/WhatIsIt.razor`, `Pages/Architecture.razor`, `README.md`, `README.es.md`.
- Excluded: `Components/CommandBuilder.razor` (targets `/load` tuning flags; unaffected by `v0.6.1`), `Pages/Profiles.razor` and `Components/ProfileComparator.razor` (load profiles unchanged in `v0.6.1`), upstream `../../DeskTop/llmtuner` files.

**Acceptance criteria**
- **`US-01 / AC-01`**: Given the site navbar and version references, when inspecting `Layout/MainLayout.razor`, `--version` in `Services/DocumentationDataService.cs`, `README.md`, and `README.es.md`, then all version indicators display `v0.6.1` / `0.6.1` with no remaining `v0.6.0` / `0.6.0` version badges or examples.
- **`US-01 / AC-02`**: Given `/commands` in both English and Spanish, when viewing the `CLI` group and `Options reference`, then `/ps`, `/unload [model]`, `/engines`, and `--path <dir>` are documented with accurate descriptions, defaults, and full runnable examples grounded in `src/cli/router.js` and `src/cli/commands/{ps,unload,engines}.js`.
- **`US-01 / AC-03`**: Given `/commands` in both English and Spanish, when viewing the `Desktop` and `Remote server` groups, then the top-level navigation tabs (`Tuner`, `Ollama`, `LM Studio`), Engine Management dashboard actions (using verbatim `src/i18n/{en,es}.js` labels), in-UI Linux Ollama `sudo` elevation, 5-second non-destructive polling, and remote-server engine proxy/403 boundaries are documented accurately.
- **`US-01 / AC-04`**: Given `/what` and `/architecture` in both English and Spanish, when inspecting capability pillars and security/authorization cards, then engine management (`/ps`, `/unload`, `/engines`), remote-blocked `DELETE /api/engines/:id/models` and `POST /api/engines/:id/storage` (403), and Ollama `OLLAMA_MODELS` systemd drop-in authorization are reflected accurately.
- **`US-01 / AC-05`**: Given the updated project, when running `dotnet build` and visiting `/`, `/what`, `/commands`, and `/architecture` in English and Spanish (including a direct-URL refresh on `/commands`), then the build succeeds with 0 errors and all updated sections render cleanly with zero console errors.

**Dependencies**: None.

**Status**: complete

### Verification Mapping (US-01)

| Story / criterion or regression risk | Test file / reproducible check procedure | Observed result and evidence |
| --- | --- | --- |
| `US-01 / AC-01` | Inspect `Layout/MainLayout.razor`, `Services/DocumentationDataService.cs`, `README.md`, `README.es.md`; verify navbar pill on `/` in browser | Passed — navbar pill renders `v0.6.1`, `--version / -v` shows `0.6.1`, `README.md` and `README.es.md` badges/text updated to `v0.6.1` |
| `US-01 / AC-02` | Verify `/ps`, `/unload [model]`, `/engines`, `--path <dir>` on `/commands` in EN and ES against `src/cli/commands/*.js` | Passed — all 3 commands and `--path <dir>` render in `/commands` CLI group and Options reference in EN and ES |
| `US-01 / AC-03` | Verify `Desktop` and `Remote server` groups on `/commands` in EN and ES; check verbatim i18n labels against `src/i18n/{en,es}.js` | Passed — `Engine management` / `Gestión de motores`, rail tabs (`Tuner`, `Ollama`, `LM Studio`), verbatim EN/ES labels, 5s polling, sudo elevation, and remote 403 boundaries verified on `/commands` |
| `US-01 / AC-04` | Verify `/what` and `/architecture` in EN and ES for engine management, remote 403 boundary, and Ollama `OLLAMA_MODELS` authorization | Passed — Pillars 4 & 6 on `/what` and `Active Server Context`, `Server Mode Security`, `Ollama Service Authorization` cards on `/architecture` verified in EN and ES |
| `US-01 / AC-05` + SPA/builder regression | Run `dotnet build` (0 errors); smoke-test `/`, `/what`, `/commands` (including `CommandBuilder` and direct reload), `/architecture` in EN/ES | Passed — `dotnet build` exited 0 (0 warnings, 0 errors); direct reload on `/commands` returned HTTP 200; `CommandBuilder` generated valid command and copied cleanly (`Copied!`); 0 console errors |

---

## US-02 — Refresh automated screenshots and Showcase walkthrough for `v0.6.1`

As a `llm-tuner` user exploring `/showcase`, I want regenerated dark-theme screenshots of the `v0.6.1` CLI and Desktop screens—including the new Engine Management dashboard and `/engines` CLI output—with accurate English and Spanish captions, so that the visual walkthrough matches the current application.

**Scope & Exclusions**
- Included: `.agents/skills/sync-llmtuner/scripts/capture.mjs`, `.agents/skills/sync-llmtuner/references/screenshots.md`, automated PNGs in `wwwroot/screenshots/` (`01-engine-selection.png`, `06-mcp-modal.png`, `07-engine-management.png`, `cli-01-menu.png`, `cli-05-help.png`, `cli-06-mcp.png`, `cli-07-engines.png`), `Services/DocumentationDataService.cs` (`GetShowcaseSections()`), and screenshot counts in `README.md` / `README.es.md`.
- Excluded: Manual-capture PNGs requiring a loaded model (`02-model-selection.png`, `03-model-loaded.png`, `04-chat-benchmark.png`, `05-settings-drawer.png`, `cli-01-wizard.png`, `cli-02-headless.png`, `cli-03-presets.png`, `cli-04-settings.png`); keep those PNGs untouched and note visual deltas in captions where relevant.

**Acceptance criteria**
- **`US-02 / AC-01`**: Given `.agents/skills/sync-llmtuner/scripts/capture.mjs`, when executed via `node .agents/skills/sync-llmtuner/scripts/capture.mjs --llmtuner ../../DeskTop/llmtuner --out wwwroot/screenshots`, then it exits `0` and atomically publishes all 7 automated PNGs (5 refreshed + `07-engine-management.png` and `cli-07-engines.png`) without modifying the user's real `~/.config/llm-tuner`.
- **`US-02 / AC-02`**: Given each regenerated and newly captured PNG, when inspected with `read_file`, then every screenshot is rendered in dark theme, displays English copy, shows `~/.config` instead of `/tmp/...` paths, and has no clipped modals, blank panels, or error banners.
- **`US-02 / AC-03`**: Given `/showcase` in both English and Spanish, when viewing the `CLI` and `Desktop` groups, then `cli-engines` (`cli-07-engines.png`) and `desktop-engines` (`07-engine-management.png`) appear with accurate bilingual captions, `cli-menu` / `cli-help` / `desktop-engine` reflect `v0.6.1`, manual-capture screens note the `v0.6.1` rail-tab delta where applicable, and `references/screenshots.md`, `README.md`, and `README.es.md` reflect the updated screenshot count (15 total: 8 CLI, 7 desktop).
- **`US-02 / AC-04`**: Given the rebuilt site on a local preview server, when visiting `/showcase` in English and Spanish (including direct-URL refresh), then every `<img>` loads cleanly (`naturalWidth > 0`) with zero broken images or console errors.

**Dependencies**: `US-01`.

**Status**: complete

### Verification Mapping (US-02)

| Story / criterion or regression risk | Test file / reproducible check procedure | Observed result and evidence |
| --- | --- | --- |
| `US-02 / AC-01` | Run `node .agents/skills/sync-llmtuner/scripts/capture.mjs --llmtuner ../../DeskTop/llmtuner --out wwwroot/screenshots` and confirm exit code `0` and 7 captured files | Passed — exited 0 in 23s and published all 7 PNGs (`01-engine-selection.png`, `06-mcp-modal.png`, `07-engine-management.png`, `cli-01-menu.png`, `cli-05-help.png`, `cli-06-mcp.png`, `cli-07-engines.png`) |
| `US-02 / AC-02` | Inspect all 7 generated PNGs with `read_file` against dark-theme, English, path-masking, and visual-integrity checklist | Passed — all 7 PNGs inspected via `read_file`: dark theme, English, `~/.config` path masking (no `/tmp/...` leaks), unclipped UI/modals; synced `desktop-engine` caption to match regenerated `01-engine-selection.png` (76.5 GB RAM, both LM Studio & Ollama installed) |
| `US-02 / AC-03` | Inspect `GetShowcaseSections()` in `Services/DocumentationDataService.cs`, `references/screenshots.md`, `README.md`, `README.es.md` | Passed — `cli-engines` and `desktop-engines` added, `cli-menu` / `cli-help` / `desktop-engine` / manual delta notes updated, screenshot counts updated to 15 (8 CLI, 7 desktop) |
| `US-02 / AC-04` + existing screenshot regression | Run `dotnet build`; open `/showcase` in EN and ES (with direct reload) and verify all 15 images report `naturalWidth > 0` and 0 console errors | Passed — `dotnet build` exited 0 (0 warnings, 0 errors); direct reload on `/showcase` returned HTTP 200; all 15/15 showcase images loaded cleanly in both EN and ES with 0 console errors and 0 failed requests |
