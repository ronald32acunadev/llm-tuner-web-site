# Verification — Build, Preview, and Smoke Tests

This repository has no automated test project. Verify every sync with a clean build and browser smoke checks across both languages and themes.

## 1. Static Build Check

Run from the repository root:

```bash
dotnet build
```

Confirm zero compilation errors. Note that `bin/` and `obj/` have historically tracked files; verify `git status --short` afterwards and leave incidental build output changes out of commits.

## 2. Local Preview Server

Default dev server (configured in `Properties/launchSettings.json`):

```bash
dotnet watch --launch-profile http
```

- Default URL: `http://localhost:5299` (HTTPS profile: `https://localhost:7154`).
- **If port `5299` is already occupied:** assume it is the user's running server. Never kill or restart it. Start your own isolated preview on an alternate port:

```bash
dotnet run --no-launch-profile --urls http://127.0.0.1:5310
```

- Remind the user to restart their server after a rebuild, because rebuilding invalidates fingerprinted `_framework/*` static assets and causes a previously running dev server to return `404`.
- Always stop any preview server you started once verification finishes.

## 3. Browser Smoke-Test Checklist

Verify each affected route in **English (`en`)** and **Spanish (`es`)**, checking both **dark and light themes** where UI styles changed:

- `/` (Overview): version pill in navbar matches target `vX.Y.Z`.
- `/what`: headline capabilities match `llm-tuner`.
- `/showcase`: both `CLI` and `Desktop` groups load every screenshot with zero broken images (`naturalWidth > 0`) and accurate captions.
- `/commands`: `CLI`, `Desktop`, and `Remote server` groups render cleanly; `CommandBuilder` generates valid commands and copy buttons work.
- `/profiles`: profile descriptions and `ProfileComparator` match current `llm-tuner` load profiles.
- `/architecture`: diagrams and engine/hardware notes match if changed.
- Direct-URL refresh check: reload any newly added or modified route directly to confirm SPA fallback works.

## 4. Release / Deploy Reference (Only When User Asks)

Never deploy unless explicitly requested:

```bash
dotnet publish -c Release
firebase deploy --only hosting
```

The publish output directory is `bin/Release/net10.0/publish/wwwroot` (configured in `firebase.json`, Firebase project `llm-tuner-b9184`).
