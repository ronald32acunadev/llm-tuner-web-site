<div align="center">

<img src="wwwroot/icon.png" alt="LLM Tuner logo" width="96" />

# llm-tuner-web-site

**Bilingual Blazor WebAssembly documentation and showcase site for `llm-tuner`.**

[![.NET 10.0](https://img.shields.io/badge/.NET-10.0-00e5ff)](llm-tuner-web-site.csproj) [![Blazor WebAssembly](https://img.shields.io/badge/Blazor-WebAssembly-0f1722)](llm-tuner-web-site.csproj) [![Docs: v0.6.1](https://img.shields.io/badge/Docs-v0.6.1-00e5ff)](Layout/MainLayout.razor) [![License: MIT](https://img.shields.io/badge/License-MIT-0f1722)](LICENSE)

[English](README.md) · [Español](README.es.md)

</div>

`llm-tuner-web-site` is the static documentation and showcase web application for the [`llm-tuner`](https://github.com/ronald32acunadev/llmtuner) CLI and desktop app (currently documenting `v0.6.1`). It gives local-LLM users a fast, zero-backend reference with live English/Spanish switching, an interactive CLI command builder, a load-profile comparator, a remote server setup guide, and screen-by-screen CLI and desktop showcases deployed to Firebase Hosting.

## Table of Contents

- [Architecture & Tech Stack](#architecture--tech-stack)
- [Prerequisites](#prerequisites)
- [Local Development Setup](#local-development-setup)
- [Pages & Key Workflows](#pages--key-workflows)
- [Build & Deployment](#build--deployment)
- [Troubleshooting & Contributing](#troubleshooting--contributing)
- [License](#license)

## Architecture & Tech Stack

The site is a standalone client-side .NET 10 Blazor WebAssembly SPA compiled to static files with no backend server, database, or runtime API dependencies. Bilingual content (`en` / `es`) and reactive language state live in [`Services/DocumentationDataService.cs`](Services/DocumentationDataService.cs), backed by data models in [`Models/SiteModels.cs`](Models/SiteModels.cs) and rendered through routed Razor views and reusable components.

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
| Data & State | Scoped `DocumentationDataService`, `ClipboardService`, `ThemeService` | [`Program.cs`](Program.cs), [`Models/SiteModels.cs`](Models/SiteModels.cs) |
| Styling | Dark design tokens (`:root` custom properties) and component CSS | [`wwwroot/css/site.css`](wwwroot/css/site.css), [`wwwroot/css/app.css`](wwwroot/css/app.css) |
| Icons & Typography | Line Awesome 1.3.0, Ubuntu & IBM Plex fonts | [`wwwroot/index.html`](wwwroot/index.html) |
| Browser Interop | `window.llmTuner` clipboard and theme helpers | [`wwwroot/js/site.js`](wwwroot/js/site.js) |
| Hosting | Firebase Hosting (project `llm-tuner-b9184`) | [`firebase.json`](firebase.json), [`.firebaserc`](.firebaserc) |

### Project Structure

```text
llm-tuner-web-site/
├── App.razor                          # Blazor router, default MainLayout, NotFound fallback
├── Program.cs                         # WebAssembly host and scoped service registration
├── _Imports.razor                     # Shared Razor @using directives
├── llm-tuner-web-site.csproj          # .NET 10 Blazor WebAssembly project manifest
├── firebase.json                      # Firebase Hosting public directory and SPA rewrites
├── .firebaserc                        # Default Firebase project alias (llm-tuner-b9184)
├── LICENSE                            # MIT license
├── Layout/
│   └── MainLayout.razor               # Persistent navbar (v0.6.1 pill, EN/ES toggle) and footer
├── Models/
│   └── SiteModels.cs                  # Data models for commands, profiles, modes, and doc sections
├── Pages/
│   ├── Home.razor                     # Landing page (/ and /overview) with install tabs and metrics
│   ├── WhatIsIt.razor                 # Core capabilities and technical pillars (/what)
│   ├── Showcase.razor                 # CLI and desktop screenshot walkthrough (/showcase)
│   ├── Commands.razor                 # CLI, desktop, and remote server reference (/commands)
│   ├── Profiles.razor                 # Load profile documentation and comparator (/profiles)
│   ├── Architecture.razor             # GGUF/VRAM math, OS config paths, and security (/architecture)
│   └── NotFound.razor                 # Fallback route (/not-found)
├── Components/
│   ├── DocsLayout.razor               # Sidebar + anchored sections layout for docs pages
│   ├── CommandBuilder.razor           # Interactive CLI command builder with --server support
│   ├── ProfileComparator.razor        # Side-by-side speed / balanced / quality profile cards
│   ├── CopyButton.razor               # One-click clipboard copy button
│   ├── LanguageToggle.razor           # Live EN / ES language switcher
│   └── ThemeToggle.razor              # Theme toggle component backed by ThemeService
├── Services/
│   ├── DocumentationDataService.cs    # Bilingual documentation content and language state
│   ├── ClipboardService.cs            # JS interop wrapper for navigator.clipboard
│   └── ThemeService.cs                # JS interop wrapper for localStorage theme state
├── Properties/
│   └── launchSettings.json            # Local http (5299) and https (7154) launch profiles
├── docs/
│   └── userstories/                   # Feature specifications and acceptance criteria
└── wwwroot/
    ├── index.html                     # Static host page, fonts, Line Awesome, and scripts
    ├── icon.png                       # App logo and favicon (512x512 PNG)
    ├── css/                           # Design tokens (site.css) and component styles (app.css)
    ├── js/site.js                     # window.llmTuner browser interop helpers
    └── screenshots/                   # 15 real CLI (8) and desktop (7) screenshots
```

## Prerequisites

| Requirement | Version / Details | Required For |
| :--- | :--- | :--- |
| [.NET SDK](https://dotnet.microsoft.com/download) | `.NET 10.0` (`net10.0`) | Local development, build, and release publish |
| [Firebase CLI](https://firebase.google.com/docs/cli) | `firebase-tools` authenticated to `llm-tuner-b9184` | Deploying to Firebase Hosting (optional) |

> [!NOTE]
> This is a static client-side Blazor WebAssembly application. No `.env` files, external API keys, or backend services are required to run it locally; `ASPNETCORE_ENVIRONMENT=Development` is configured automatically in [`Properties/launchSettings.json`](Properties/launchSettings.json).

## Local Development Setup

Clone the repository, compile the project, and start the local development server with hot reload:

```bash
git clone https://github.com/ronald32acunadev/llm-tuner-web-site.git
cd llm-tuner-web-site
dotnet build
dotnet watch --launch-profile http
```

### Launch Profiles

| Profile | Command | Local URL |
| :--- | :--- | :--- |
| `http` | `dotnet watch --launch-profile http` | `http://localhost:5299` |
| `https` | `dotnet watch --launch-profile https` | `https://localhost:7154` (also listens on `http://localhost:5299`) |

## Pages & Key Workflows

### Routed Views

| Route | Component | Purpose |
| :--- | :--- | :--- |
| `/`, `/overview` | [`Pages/Home.razor`](Pages/Home.razor) | Hero, install tabs (`npm`, `npx`, `git clone`), benchmark telemetry cards, and module directory |
| `/what` | [`Pages/WhatIsIt.razor`](Pages/WhatIsIt.razor) | Ten technical pillars covering deterministic tuning, multi-GPU topology, MCP integration, and remote server mode |
| `/showcase` | [`Pages/Showcase.razor`](Pages/Showcase.razor) | Screen-by-screen walkthrough featuring 15 real screenshots (8 CLI, 7 desktop) from `wwwroot/screenshots/` |
| `/commands` | [`Pages/Commands.razor`](Pages/Commands.razor) | Full CLI slash-command reference (`/load`, `/ps`, `/unload`, `/engines`, `/chat`, `/mcp`, `/presets`, `/serve`, `/settings`, `/help`), desktop flows and engine management, Remote Server Guide, and interactive Command Builder |
| `/profiles` | [`Pages/Profiles.razor`](Pages/Profiles.razor) | Deep dive into `speed`, `balanced`, and `quality` profiles with the side-by-side `ProfileComparator` |
| `/architecture` | [`Pages/Architecture.razor`](Pages/Architecture.razor) | Per-OS config/preset paths (`LLM_TUNER_CONFIG_DIR`), GGUF/VRAM accounting, PCIe topology, hardware fingerprinting, and remote server security |
| `/not-found` | [`Pages/NotFound.razor`](Pages/NotFound.razor) | Fallback page rendered by [`App.razor`](App.razor) for unknown routes |

### Key Interactive Capabilities

- **Live Bilingual Documentation (`EN` / `ES`)**: [`Components/LanguageToggle.razor`](Components/LanguageToggle.razor) updates [`Services/DocumentationDataService.cs`](Services/DocumentationDataService.cs) and re-renders every page and component without reloading.
- **Unified Documentation Layout**: `/commands`, `/showcase`, and `/profiles` share [`Components/DocsLayout.razor`](Components/DocsLayout.razor) with a sticky desktop sidebar, collapsible mobile navigation, anchored headings, and copyable code blocks.
- **Interactive CLI Command Builder**: [`Components/CommandBuilder.razor`](Components/CommandBuilder.razor) lets users pick an engine (`lmstudio` or `ollama`), model key, context shorthand (`4k`, `8k`, `16k`, `32k`, `64k`), load profile, optional remote target (`--server`), and modifier flags (`--yes`, `--force`, `--dry-run`, `--json`), with one-click copy.
- **Remote Server Guide**: The `Remote server` section on `/commands` documents hosting a GPU machine via `/serve`, Bearer token authentication, desktop client configuration, and CLI `--server` usage.
- **Load Profile Comparator**: [`Components/ProfileComparator.razor`](Components/ProfileComparator.razor) compares KV cache types, target variants, trade-offs, and recommended conditions across `speed`, `balanced` (default), and `quality`.
- **Feature Specifications**: Detailed user stories and acceptance criteria live in [`docs/userstories/`](docs/userstories/).

## Build & Deployment

### Verification

No automated test project is configured in this repository. Before committing or deploying, run a build and smoke-test affected routes in the browser:

```bash
dotnet build
```

Verify modified pages in both English and Spanish, and open changed routes directly with a browser refresh to confirm SPA routing works.

### Production Publish & Firebase Hosting

`dotnet publish -c Release` generates the static site into `bin/Release/net10.0/publish/wwwroot`, which matches `hosting.public` in [`firebase.json`](firebase.json) with a catch-all rewrite to `/index.html`:

```bash
dotnet publish -c Release
firebase deploy --only hosting
```

> [!TIP]
> The repository currently tracks `bin/` and `obj/` build outputs. Leave incidental changes under `bin/` and `obj/` out of pull request diffs when making source or documentation edits.

## Troubleshooting & Contributing

### Troubleshooting

| Symptom | Cause | Resolution |
| :--- | :--- | :--- |
| Deep links (for example `/commands` or `/profiles`) return 404 on a static host | Missing SPA fallback rewrite | Use Firebase Hosting with [`firebase.json`](firebase.json) (`**` -> `/index.html`) or configure your static host to rewrite unknown paths to `/index.html`. |
| UI copy updates only in one language | Only the `en` or `es` branch was edited | Update both English and Spanish strings in [`Services/DocumentationDataService.cs`](Services/DocumentationDataService.cs) and affected `.razor` files. |
| Large unexpected diff after running `dotnet build` | Tracked artifacts under `bin/` and `obj/` changed | Discard unrelated `bin/` and `obj/` changes before committing. |

### Getting Help & Contributing

- **Issues & Support**: Report website bugs or documentation gaps on the [repository issue tracker](https://github.com/ronald32acunadev/llm-tuner-web-site/issues). For issues with the `llm-tuner` CLI or desktop app itself, use the [upstream `llmtuner` repository](https://github.com/ronald32acunadev/llmtuner/issues).
- **Maintainer**: Maintained by Ronald Daniel Acuña Arias ([`@ronald32acunadev`](https://github.com/ronald32acunadev)).
- **Pull Requests**: Contributions are welcome. Follow these repository conventions:
  - Use Conventional Commit subjects (for example `docs: update command reference`).
  - Use four-space indentation in C# and Razor, PascalCase for components and public members, and camelCase for local variables.
  - Keep English and Spanish copy synchronized whenever user-facing text changes.
  - Reuse design tokens from [`wwwroot/css/site.css`](wwwroot/css/site.css) and place component-specific styles in [`wwwroot/css/app.css`](wwwroot/css/app.css).
  - Verify with `dotnet build` and manual browser checks, and exclude incidental `bin/` and `obj/` changes from your diff.

## License

MIT License — Copyright (c) 2026 Ronald Daniel Acuña Arias. See [`LICENSE`](LICENSE) for the full text.
