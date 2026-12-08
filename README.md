<div align="center">

<img src="wwwroot/icon.png" alt="LLM Tuner logo" width="96" />

# llm-tuner-web-site

**Bilingual Blazor WebAssembly documentation and showcase site for `llm-tuner`.**

[![.NET 10.0](https://img.shields.io/badge/.NET-10.0-00e5ff)](llm-tuner-web-site.csproj) [![Blazor WebAssembly](https://img.shields.io/badge/Blazor-WebAssembly-0f1722)](llm-tuner-web-site.csproj) [![License: MIT](https://img.shields.io/badge/License-MIT-00e5ff)](LICENSE)

</div>

`llm-tuner-web-site` is the static marketing and documentation web application for the [`llm-tuner`](https://github.com/ronald32acunadev/llmtuner) CLI and desktop app (currently documenting `v0.6.0`). It gives users a fast, zero-backend reference with live English/Spanish switching, an interactive CLI command builder, a load-profile comparator, and screen-by-screen CLI and desktop showcases deployed to Firebase Hosting.

## Table of Contents

- [Architecture & Tech Stack](#architecture--tech-stack)
- [Prerequisites](#prerequisites)
- [Local Development Setup](#local-development-setup)
- [Pages & Key Workflows](#pages--key-workflows)
- [Build & Deployment](#build--deployment)
- [Troubleshooting & Contributing](#troubleshooting--contributing)
- [License](#license)

## Architecture & Tech Stack

The application is a standalone client-side Blazor WebAssembly SPA compiled to static assets with no backend server, database, or runtime API calls. Structured documentation content and in-memory language state (`en` / `es`) live in [`Services/DocumentationDataService.cs`](Services/DocumentationDataService.cs) and are rendered across routed Razor pages and reusable components.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#0f1722", "primaryTextColor": "#e2e8f0", "primaryBorderColor": "#00e5ff", "lineColor": "#00e5ff"}}}%%
flowchart LR
  Browser["Browser (Blazor WASM)"] --> Router["App.razor + MainLayout"]
  Router --> Pages["Pages/*.razor"]
  Pages --> Components["DocsLayout, CommandBuilder, ProfileComparator"]
  Pages --> Data["DocumentationDataService (EN/ES)"]
  Components --> Data
  Components --> Interop["ClipboardService -> site.js"]
  Publish["dotnet publish -c Release"] --> Hosting["Firebase Hosting (SPA Rewrite)"]
  Hosting --> Browser
```

### Tech Stack

| Layer | Technology | Source |
| :--- | :--- | :--- |
| Framework | .NET 10 (`net10.0`), Blazor WebAssembly (`10.0.12`) | [`llm-tuner-web-site.csproj`](llm-tuner-web-site.csproj) |
| Styling | Dark design tokens (`:root` custom properties) | [`wwwroot/css/site.css`](wwwroot/css/site.css) |
| Icons & Fonts | Line Awesome 1.3.0, Ubuntu & IBM Plex fonts | [`wwwroot/index.html`](wwwroot/index.html) |
| Browser Interop | `window.llmTuner` (clipboard & theme storage) | [`wwwroot/js/site.js`](wwwroot/js/site.js) |
| Hosting | Firebase Hosting (project `llm-tuner-b9184`) | [`firebase.json`](firebase.json), [`.firebaserc`](.firebaserc) |

### Project Structure

```text
llm-tuner-web-site/
├── App.razor                          # Blazor router, default MainLayout, NotFound fallback
├── Program.cs                         # WebAssembly host & scoped service registration
├── _Imports.razor                     # Shared Razor @using directives
├── llm-tuner-web-site.csproj          # .NET 10 Blazor WebAssembly project manifest
├── firebase.json                      # Firebase Hosting public directory and SPA rewrites
├── .firebaserc                        # Default Firebase project alias (llm-tuner-b9184)
├── Properties/
│   └── launchSettings.json            # Local http (5299) and https (7154) profiles
├── Layout/
│   └── MainLayout.razor               # Top navbar, v0.6.0 pill, EN/ES toggle, footer
├── Pages/
│   ├── Home.razor                     # "/" and "/overview" — hero, install tabs, benchmarks
│   ├── WhatIsIt.razor                 # "/what" — deterministic tuning pillars
│   ├── Showcase.razor                 # "/showcase" — CLI & desktop screenshots
│   ├── Commands.razor                 # "/commands" — CLI, desktop & remote server docs
│   ├── Profiles.razor                 # "/profiles" — load profile docs & comparator
│   ├── Architecture.razor             # "/architecture" — persistence paths & security
│   └── NotFound.razor                 # "/not-found" — 404 fallback page
├── Components/
│   ├── DocsLayout.razor               # Sidebar navigation + anchored documentation sections
│   ├── CommandBuilder.razor           # Interactive llm-tuner CLI command generator
│   ├── ProfileComparator.razor        # Side-by-side speed / balanced / quality comparison
│   ├── LanguageToggle.razor           # EN / ES switcher bound to DocumentationDataService
│   ├── CopyButton.razor               # One-click clipboard copy button
│   └── ThemeToggle.razor              # Dark/light toggle component (not currently mounted)
├── Models/
│   └── SiteModels.cs                  # CliCommand, LoadProfileInfo, DocSection, DocGroup
├── Services/
│   ├── DocumentationDataService.cs    # Bilingual content source & language state
│   ├── ClipboardService.cs            # IJSRuntime wrapper for clipboard copy
│   └── ThemeService.cs                # IJSRuntime wrapper for data-theme persistence
├── wwwroot/
│   ├── index.html                     # SPA shell, fonts, icons, WebAssembly bootstrap
│   ├── icon.png                       # 512x512 site logo & favicon
│   ├── css/site.css                   # Design system tokens and layout styles
│   ├── js/site.js                     # window.llmTuner browser interop helpers
│   └── screenshots/                   # Captured CLI and desktop app PNG screenshots
└── docs/userstories/                  # Feature user stories and verification records
```

> [!NOTE]
> This site documents the separate [`llm-tuner`](https://github.com/ronald32acunadev/llmtuner) repository. Flags, load profiles, screenshots in `wwwroot/screenshots/`, and the `v0.6.0` version badge in [`Layout/MainLayout.razor`](Layout/MainLayout.razor) are maintained in sync with upstream releases rather than generated at build time.

## Prerequisites

- **[.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0)** — required to build, run, and publish the Blazor WebAssembly project (`net10.0`).
- **[Firebase CLI](https://firebase.google.com/docs/cli)** (`firebase`) — optional; required only when deploying to Firebase Hosting.

## Local Development Setup

1. Clone the repository:

```bash
git clone https://github.com/ronald32acunadev/llm-tuner-web-site.git
cd llm-tuner-web-site
```

2. Run the development server with hot reload (listens on `http://localhost:5299` and `https://localhost:7154` per [`Properties/launchSettings.json`](Properties/launchSettings.json)):

```bash
dotnet watch
```

3. Or run without hot reload on the HTTP profile (`http://localhost:5299`):

```bash
dotnet run --launch-profile http
```

4. Verify compilation without starting the server:

```bash
dotnet build
```

## Pages & Key Workflows

### Routed Pages

| Route | Component | Highlights |
| :--- | :--- | :--- |
| `/`, `/overview` | [`Pages/Home.razor`](Pages/Home.razor) | Hero section, `npm` / `npx` / `git clone` install tabs, benchmark telemetry figures |
| `/what` | [`Pages/WhatIsIt.razor`](Pages/WhatIsIt.razor) | 10 capability pillars covering deterministic tuning, multi-GPU, MCP, and remote server mode |
| `/showcase` | [`Pages/Showcase.razor`](Pages/Showcase.razor) | `DocsLayout` gallery of CLI and Electron desktop screenshots from `wwwroot/screenshots/` |
| `/commands` | [`Pages/Commands.razor`](Pages/Commands.razor) | CLI slash commands, desktop flows, remote server guide, and interactive `CommandBuilder` (`--engine`, `--model`, `--ctx`, `--profile`, `--server`, `--yes`, `--force`, `--dry-run`, `--json`) |
| `/profiles` | [`Pages/Profiles.razor`](Pages/Profiles.razor) | Load-profile guidance plus `ProfileComparator` comparing `speed`, `balanced`, and `quality` |
| `/architecture` | [`Pages/Architecture.razor`](Pages/Architecture.razor) | Per-OS preset/config paths (`LLM_TUNER_CONFIG_DIR`), GGUF/VRAM accounting, PCIe topology, and remote server security |
| `/not-found` | [`Pages/NotFound.razor`](Pages/NotFound.razor) | Fallback page configured in [`App.razor`](App.razor) |

### Localization & Content Updates

- **In-memory bilingual switching**: [`Services/DocumentationDataService.cs`](Services/DocumentationDataService.cs) is registered as a scoped service in [`Program.cs`](Program.cs) and exposes `CurrentLanguage` (`"en"` or `"es"`) with `OnLanguageChanged`. Language state resets to English on a full browser reload.
- **Documentation pages**: `/commands`, `/showcase`, and `/profiles` render sections returned by `GetDocSections()`, `GetShowcaseSections()`, and `GetProfileSections()` through [`Components/DocsLayout.razor`](Components/DocsLayout.razor). Update text, code examples, and option lists in [`Services/DocumentationDataService.cs`](Services/DocumentationDataService.cs).
- **Project docs & workflow records**: Feature specifications and verification logs live in [`docs/userstories/`](docs/userstories/); agent and contributor guidance lives in [`AGENTS.md`](AGENTS.md) and [`CLAUDE.md`](CLAUDE.md).

## Build & Deployment

1. Produce the release WebAssembly bundle:

```bash
dotnet publish -c Release
```

2. Deploy the published static site to Firebase Hosting (targets project `llm-tuner-b9184` in [`.firebaserc`](.firebaserc)):

```bash
firebase deploy --only hosting
```

[`firebase.json`](firebase.json) serves `bin/Release/net10.0/publish/wwwroot` and rewrites all routes (`**`) to `/index.html` so direct links to client-side routes work on reload.

> [!IMPORTANT]
> Always publish using the default output directory (`dotnet publish -c Release`). Passing a custom output path such as `-o dist` writes outside `bin/Release/net10.0/publish/wwwroot`, and `firebase deploy --only hosting` will not pick up the new build.

## Troubleshooting & Contributing

### Known Notes

- **Port `5299` already in use**: Launch on an alternate port (matching `site-alt` in [`.claude/launch.json`](.claude/launch.json)):

```bash
dotnet run --no-launch-profile --urls http://localhost:5310
```

- **No automated test suite**: This repository has no unit test project or linter configured. Verify changes by running `dotnet build` and checking every affected route in both `EN` and `ES` in the browser.
- **Dark-only theme**: [`wwwroot/css/site.css`](wwwroot/css/site.css) defines a dark palette only. Although [`Services/ThemeService.cs`](Services/ThemeService.cs) and [`Components/ThemeToggle.razor`](Components/ThemeToggle.razor) persist `data-theme` to `localStorage` (`llmtuner-theme`), `ThemeToggle` is not mounted in [`Layout/MainLayout.razor`](Layout/MainLayout.razor) and no light-theme CSS overrides are defined.

### Help & Contributions

- **Maintainer**: Ronald Daniel Acuña Arias ([@ronald32acunadev](https://github.com/ronald32acunadev))
- **Issues & Support**: Report bugs or documentation drift in the [GitHub issue tracker](https://github.com/ronald32acunadev/llm-tuner-web-site/issues).
- **Pull Requests**: Pull requests are welcome. Ensure `dotnet build` succeeds, verify affected routes in the browser in both English and Spanish, and follow the conventions in [`AGENTS.md`](AGENTS.md) and [`CLAUDE.md`](CLAUDE.md).

## License

Released under the **MIT** License — Copyright © 2026 Ronald Daniel Acuña Arias. See [`LICENSE`](LICENSE) for the full text.
