# Content Map — `llm-tuner` to `llm-tuner-web-site`

Use this map during steps 1–4 of `SKILL.md` to trace changes from `../../DeskTop/llmtuner` to their exact locations in this Blazor WebAssembly site.

## Primary Sources in `../../DeskTop/llmtuner`

Read these targeted files rather than dumping full diffs:

| Domain | Files in `../../DeskTop/llmtuner` |
| --- | --- |
| Release version | `package.json` (`version`), `git log --oneline` (`bump` / `prepare` / release commits) |
| User-facing strings (EN/ES) | `src/i18n/en.js`, `src/i18n/es.js` (`cli.*`, `web.*`, profile and server labels) |
| CLI routing and flags | `src/cli/router.js`, `src/cli/commands/*.js`, `src/cli/profile.js`, `src/cli/server-login.js` |
| Desktop web UI and panels | `src/web/server.js`, `src/web/public/index.html`, `src/web/public/app.js`, `src/web/public/*.js` |
| Electron wrapper | `electron/` |
| Feature summary and examples | `README.md`, `README.es.md` |

Skip purely internal changes (refactors, internal engine fixes with no visible behavior change, unit test tweaks).

## Site Destinations in `llm-tuner-web-site`

Every user-facing string must be updated in **both English and Spanish**. Keep CLI commands, flags, slash commands, paths, and identifiers in English across both languages.

| Change in `llm-tuner` | Site file and symbol |
| --- | --- |
| Version pill and release links | `Layout/MainLayout.razor` (`<span class="pill">vX.Y.Z</span>`), `--version` examples in `Services/DocumentationDataService.cs`, version badges/links in `README.md` and `README.es.md` |
| CLI reference cards and flags | `Services/DocumentationDataService.cs` (`GetCommands()`, `GetDocSections()` under group `"cli"`) |
| Desktop app workflow docs | `Services/DocumentationDataService.cs` (`GetDocSections()` under group `"desktop"`) |
| Remote server / shared hosting docs | `Services/DocumentationDataService.cs` (`GetDocSections()` under group `"remote"`) |
| Command page groups | `Pages/Commands.razor` (`groups` list: `cli`, `desktop`, `remote`) |
| Interactive command builder options | `Components/CommandBuilder.razor` (rendered via `SectionFooter` on `cli-builder` in `Pages/Commands.razor`) |
| Showcase screenshots and captions | `Services/DocumentationDataService.cs` (`GetShowcaseSections()` under groups `"cli"` and `"desktop"`); `Pages/Showcase.razor` |
| Load profiles and optimization docs | `Services/DocumentationDataService.cs` (`GetProfileSections()`, `GetProfiles()`); `Pages/Profiles.razor`; `Components/ProfileComparator.razor` |
| Execution modes | `Services/DocumentationDataService.cs` (`GetExecutionModes()`) |
| Overview / headline capabilities | `Pages/Home.razor`, `Pages/WhatIsIt.razor` |
| Architecture and hardware diagrams | `Pages/Architecture.razor` |

## Conventions to Preserve

- Bilingual state lives in `DocumentationDataService` (`isEs ? "..." : "..."` inside `Services/DocumentationDataService.cs`, or `DocData.CurrentLanguage == "es" ? ... : ...` in Razor views).
- Use CSS tokens from `wwwroot/css/site.css` (`--color-*`) and component styles in `wwwroot/css/app.css`.
- Use Line Awesome icons (`las la-*`, `lab la-*`) already loaded by `wwwroot/index.html`.
- Keep `DocSection.Group` aligned with `DocGroup.Id` on `Pages/Commands.razor`, `Pages/Showcase.razor`, and `Pages/Profiles.razor`.
