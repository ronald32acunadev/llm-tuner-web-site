# Repository Guidelines

This repository hosts the documentation and showcase site for `llm-tuner`. It is a client-side .NET 10 Blazor WebAssembly app, separate from the CLI and desktop app.

## Build and Run Locally

Use the .NET 10 SDK and run these commands from the repository root:

- `dotnet watch --launch-profile http` runs the site with hot reload at `http://localhost:5299`.
- `dotnet build` compiles the C# and Razor sources.
- `dotnet publish -c Release` produces the static site at `bin/Release/net10.0/publish/wwwroot`, the directory configured in `firebase.json`.

## Project Structure

- `Pages/` contains routed views, `Components/` contains reusable Razor components, and `Layout/` contains the shared layout. `App.razor` configures routing; `Program.cs` registers services.
- `Services/DocumentationDataService.cs` holds bilingual documentation content; `Models/SiteModels.cs` defines its data models.
- `wwwroot/` holds CSS, browser interop, and screenshots. Feature acceptance criteria live under `docs/userstories/`.
- `.agents/skills/sync-llmtuner/SKILL.md` defines the project skill for syncing bilingual site content, version metadata, and screenshots with the `llm-tuner` source repository (`../../DeskTop/llmtuner`).

## Coding Style

Use four-space indentation in C# and Razor, PascalCase for component files and public C# members, and camelCase for local variables. Update both English and Spanish when changing localized copy. Reuse CSS variables from `wwwroot/css/site.css`; put component styles in `wwwroot/css/app.css`.

## Testing

No automated test project or coverage threshold is configured. For site changes, run `dotnet build`, then smoke-test affected routes in the browser. For UI changes, check the relevant interactions in both languages and themes. When changing routing, open the affected URL directly and refresh it.

## Commits and Pull Requests

Use Conventional Commit subjects, following recent examples such as `docs: add comprehensive README.md`. Keep changes focused and leave incidental changes to tracked `bin/` and `obj/` files out of the diff. In the PR, summarize the change, link the relevant issue or user story when available, list verification steps, and include screenshots for visible UI changes.
