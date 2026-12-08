# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Documentation/marketing site for the `llm-tuner` CLI and desktop app (a separate project). It is a client-only .NET 10 Blazor WebAssembly SPA with no backend API, deployed to Firebase Hosting. All site content is static C# data; there is no CMS or fetched JSON.

## Commands

```bash
dotnet watch                       # dev server with hot reload (http://localhost:5299, https://localhost:7154)
dotnet build                       # compile; the only static check available
dotnet publish -c Release          # outputs bin/Release/net10.0/publish/wwwroot
firebase deploy --only hosting     # deploys the publish output to project llm-tuner-b9184
```

There is no test project, linter, or JS build step. Verify changes with `dotnet build` and by running the site.

## Architecture

- **Content lives in one service.** `Services/DocumentationDataService.cs` (~1300 lines) holds every piece of page content: CLI commands, doc sections, showcase sections, load profiles, execution modes. Each `Get*()` method builds its lists on every call, choosing text with `isEs ? "..." : "..."`. Editing site copy almost always means editing this file, and every string must be written in both English and Spanish.
- **Bilingual state.** `DocumentationDataService` is a scoped service that also owns `CurrentLanguage` (`en`/`es`, not persisted) and an `OnLanguageChanged` event. Any page or component that renders localized text must subscribe in `OnInitialized`, call `InvokeAsync(StateHasChanged)` in the handler, and unsubscribe in `Dispose` (`@implements IDisposable`). Small UI strings not in the service are inlined as `DocData.CurrentLanguage == "es" ? ... : ...`.
- **Docs pages are data-driven.** `Components/DocsLayout.razor` renders a sidebar + content from a `List<DocSection>` (models in `Models/SiteModels.cs`) and a `List<DocGroup>`; sections are matched to groups by `DocSection.Group == DocGroup.Id`, and anchors are `{Route}#{Section.Id}`. Pages such as `Pages/Commands.razor` pass a `SectionFooter` render fragment to inject interactive components (e.g. `CommandBuilder`) under a specific section id.
- **JS interop.** `wwwroot/js/site.js` defines a global `window.llmTuner` object (`copyToClipboard`, `setTheme`, `getTheme`, `initTheme`). `ThemeService` and `ClipboardService` call these by name, so renaming a JS function breaks them silently at runtime. Theme is stored in `localStorage` under `llmtuner-theme`.
- **Routing/hosting.** Pages use `@page` routes; `App.razor` uses `Pages/NotFound.razor` as `NotFoundPage`. `firebase.json` rewrites all paths to `/index.html` for SPA deep links.
- **Styling.** Design tokens (CSS variables like `--color-text-strong`) are in `wwwroot/css/site.css`; component styles in `wwwroot/css/app.css`. Icons are Line Awesome and fonts are Ubuntu / IBM Plex, all loaded from CDNs in `wwwroot/index.html`. Screenshots referenced by `DocSection.ImagePath` live in `wwwroot/screenshots/`.
- **Version string.** The documented `llm-tuner` version appears in `Layout/MainLayout.razor` and in text inside `DocumentationDataService.cs`; keep them in sync when bumping.

## Repository notes

- `bin/` and `obj/` are tracked in git; avoid committing incidental build output changes unless intended.
- `docs/userstories/<feature>/README.md` holds per-feature user stories with acceptance criteria (`US-xx / AC-xx`) and a status section.
- `scripts/ask_local_llm.py` sends a code request to a local LM Studio/Ollama model and reads its system rules from `.agents/local-llm-prompt-rules.md` (not currently in the repo). `scripts/configure_ollama_models.sh` is a machine-specific root setup script, unrelated to the site build.
