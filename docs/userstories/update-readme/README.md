# Update and Synchronize Project READMEs

Restore and modernize `README.md` and `README.es.md` to reflect the current state of `llm-tuner-web-site` (v0.6.0, .NET 10 Blazor WebAssembly, Firebase Hosting, updated project structure, and documented features).

## Facts (Checked against repository files)

- Target framework: .NET 10.0 Blazor WebAssembly (`llm-tuner-web-site.csproj`).
- Packages: `Microsoft.AspNetCore.Components.WebAssembly` 10.0.12, `Microsoft.AspNetCore.Components.WebAssembly.DevServer` 10.0.12.
- Core documented npm package version: `v0.6.0` (confirmed in `Layout/MainLayout.razor` line 12 and `Services/DocumentationDataService.cs`).
- Firebase Hosting target: project `llm-tuner-b9184` via `.firebaserc` and `firebase.json` pointing to `bin/Release/net10.0/publish/wwwroot`.
- Local dev ports: `http://localhost:5299` and `https://localhost:7154` (`Properties/launchSettings.json`).
- Architecture: Blazor WebAssembly client with no backend API, scoped `DocumentationDataService` for bilingual state (`en`/`es`), dark theme tokens in `wwwroot/css/site.css`, Line Awesome icons, Ubuntu fonts.
- Missing files in working tree: `README.md` and `README.es.md` are deleted in the working tree and drift from current version `0.6.0` and recent features (Remote Server Guide).

---

## Backlog

### US-01 — Restore, modernize, and synchronize `README.md` and `README.es.md`

As a developer or visitor to `llm-tuner-web-site`, I want up-to-date `README.md` and `README.es.md` files matching Archetype C (Web Application), so that I can understand, run, build, and deploy the documentation website accurately.

#### Acceptance Criteria

- **`US-01 / AC-01`**: Restore `README.md` (English) and `README.es.md` (Spanish) following Archetype C (Web Application / Client SPA) with complete bilingual parity.
- **`US-01 / AC-02`**: Bump documented package version from `v0.4.2` to `v0.6.0` in badges, lead text, and release links to match `Layout/MainLayout.razor`.
- **`US-01 / AC-03`**: Update Project Structure tree to include `Models/SiteModels.cs` and accurate component/service directories.
- **`US-01 / AC-04`**: Update Key Features to document the Remote Server Guide (CLI & Desktop setup) and Command Builder server/shorthand options.
- **`US-01 / AC-05`**: Ensure zero hallucinated scripts or dead headings: document only proven commands (`dotnet watch`, `dotnet build`, `dotnet publish -c Release`, `firebase deploy --only hosting`) and verify all relative file links (`LICENSE`, `README.es.md`, `README.md`).

#### Dependencies

None.

#### Execution Mode

Pending approval.

#### Status

Pending

---

## Verification Mapping & Evidence

| Story / criterion or change-related regression risk | Test file and test name, or reproducible manual procedure | Observed result and evidence |
| --- | --- | --- |
| `US-01 / AC-01` | Structural review: Verify English/Spanish header parity, badges, language switchers, and section structure | Pending |
| `US-01 / AC-02` | Ground-truth check: Compare version badges and text against `Layout/MainLayout.razor` (`v0.6.0`) | Pending |
| `US-01 / AC-03` | File audit: Verify every path listed in Project Structure exists in the working directory | Pending |
| `US-01 / AC-04` | Feature audit: Cross-reference documented features with `docs/userstories/remote-server-guide/` and `Services/DocumentationDataService.cs` | Pending |
| `US-01 / AC-05` | Build and link verification: Run `dotnet build`, verify command syntax, and check relative markdown links | Pending |
