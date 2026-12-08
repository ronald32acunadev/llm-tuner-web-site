---
name: sync-llmtuner
description: "Trigger: llm-tuner changed, sync site, update site content, refresh screenshots, version pill. Sync site content and screenshots with llm-tuner."
license: MIT
metadata:
  author: "Ronald Daniel Acuña Arias"
  version: "2.1.0"
---

## Activation Contract

Load when the user says `llm-tuner` changed, asks to sync/update/refresh site content, version pill, or screenshots, or reports missing `llm-tuner` features. Default source repo: `../../DeskTop/llmtuner`.

## Hard Rules

- Run every step in order without pausing unless a step fails or a Decision Gate requires asking.
- Ground all facts in `llm-tuner` source files (`references/content-map.md`); never infer behavior. Quote desktop labels verbatim from `src/i18n/en.js` and `src/i18n/es.js`.
- Never trust `llm-tuner --help` alone; verify commands and flags in `src/cli/router.js` and `src/cli/commands/*.js`.
- Update English and Spanish together; keep commands, flags, paths, and identifiers in English.
- Use full runnable commands in examples, never bare flags.
- Follow active project rules (`AGENTS.md`, `CLAUDE.md`, `/pumba-projectsetup`) for code changes and delegation.
- Never stop or restart a dev server you did not start; stop your own preview after verification.
- Do not commit or deploy unless asked.

## Decision Gates

| Situation | Action |
| --- | --- |
| `../../DeskTop/llmtuner` missing | Find via `find ../.. -maxdepth 3 -type d -name llmtuner`, use it, and update this skill |
| `package.json` version unpublished on npm | Ask before syncing an unreleased version |
| Uncommitted `README.md` changes in `llm-tuner` | Sync only after confirming each claim in source |
| Versions match, no post-release commits | Run coverage audit (step 3); stop only if no gaps exist |
| Manual-capture screen changed | Keep PNG, note delta in caption, inform user |
| Port `5299` busy | Leave user server alone; preview on port `5310` and remind user to restart after rebuild |

## Execution Steps

1. Compare `Layout/MainLayout.razor` version pill with `../../DeskTop/llmtuner/package.json`; find the release commit for the site's version.
2. Inspect post-release changes (`git log`, `git diff --stat -- src electron`, `git diff -- README.md`), skipping internal-only changes.
3. Audit coverage: map `llm-tuner` README sections, CLI commands, and `src/i18n` groups via `references/content-map.md`; list gaps.
4. Update bilingual site content for every change and gap.
5. Refresh automated screenshots per `references/screenshots.md` and inspect each regenerated PNG with `read_file`.
6. Build and verify per `references/verification.md`.

## Output Contract

Report in the user's language:
- `llm-tuner` version range synced (or already current).
- Site files changed and gaps closed.
- Screenshots regenerated and screens needing manual capture.
- Verification results (including skipped/blocked checks).
- Upstream `llm-tuner` issues noticed (e.g. incomplete `--help`).
- Confirmation that nothing was committed or deployed unless requested.

## References

- `references/content-map.md` — `llm-tuner` source files and matching site locations.
- `references/screenshots.md` — capture script invocation, automated vs manual PNGs, and visual checks.
- `references/verification.md` — build, local preview, and browser verification steps.
- `scripts/capture.mjs` — headless screenshot capture script for CLI and desktop screens.
