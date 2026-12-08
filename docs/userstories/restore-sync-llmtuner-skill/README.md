# Restore and Modernize `sync-llmtuner` Skill

Restore the previously deleted `sync-llmtuner` skill from Git history (`4c26510~1`) into the repository's tracked cross-agent skills directory (`.agents/skills/sync-llmtuner/`), complete its missing reference files, fix stale paths/architecture mappings, and validate the screenshot capture script.

## Facts (Checked against repository files and Git history)

- Historical skill commits: introduced in `d6cfee0`, hardened in `8ffa7d2` and `9279669`, updated to v2.0.0 in `3807a5b`, deleted in `4c26510`.
- Missing references in v2.0.0 (`3807a5b`): `SKILL.md` linked `references/content-map.md`, `references/screenshots.md`, and `references/verification.md`, which were never committed; v1 (`9279669`) contained the full mapping and workflow inline.
- Why `.agents/skills/sync-llmtuner/` instead of `.claude/skills/sync-llmtuner/`: `.claude/` is ignored by `.gitignore` (line 5), whereas `.agents/` is tracked in Git and natively discovered by Antigravity and cross-agent skill registries.
- Source repository path on disk: `../../DeskTop/llmtuner` (`/run/media/ronald/DataBases/Proyects/Personal/DeskTop/llmtuner`; capital `T` on case-sensitive Linux).
- Current site architecture: `Pages/Commands.razor`, `Pages/Showcase.razor`, and `Pages/Profiles.razor` render via `Components/DocsLayout.razor` fed by `Services/DocumentationDataService.cs` (`GetDocSections`, `GetShowcaseSections`, `GetProfileSections`, `GetCommands`, `GetProfiles`, `GetExecutionModes`). Historical `TerminalMockup.razor` and `DesktopAppMockup.razor` no longer exist.
- Exclusions: this backlog restores and validates the skill itself; it does **not** sync site content from `llm-tuner` `0.6.1` or overwrite `wwwroot/screenshots/`.

---

## Backlog

### US-01 — Restore and modernize `sync-llmtuner` skill contract and references

As a maintainer using AI agents in `llm-tuner-web-site`, I want the `sync-llmtuner` skill restored under `.agents/skills/sync-llmtuner/` with complete `references/` docs aligned to the current site structure and `skill-creator` rules, so that any agent can discover and run site syncs without broken links or outdated component names.

#### Acceptance Criteria

- **`US-01 / AC-01`**: Create `.agents/skills/sync-llmtuner/SKILL.md` adhering to the LLM-first style guide (valid quoted single-line trigger-first `description` <= 250 chars, complete frontmatter, section order: Activation Contract, Hard Rules, Decision Gates, Execution Steps, Output Contract, References, and concise body under 700 tokens) pointing to `../../DeskTop/llmtuner` as the default source path.
- **`US-01 / AC-02`**: Create `.agents/skills/sync-llmtuner/references/content-map.md` mapping `llm-tuner` source files (`package.json`, `src/i18n/en.js`, `src/i18n/es.js`, `src/cli/router.js`, `src/cli/commands/*.js`, `src/web/public/`, `README.md`, `README.es.md`) to actual current site files (`Layout/MainLayout.razor`, `Services/DocumentationDataService.cs`, `Pages/*.razor`, `Components/CommandBuilder.razor`, `Components/ProfileComparator.razor`, `README.md`, `README.es.md`), with no references to removed components (`TerminalMockup.razor`, `DesktopAppMockup.razor`).
- **`US-01 / AC-03`**: Create `.agents/skills/sync-llmtuner/references/screenshots.md` documenting the exact `node .agents/skills/sync-llmtuner/scripts/capture.mjs --llmtuner ../../DeskTop/llmtuner --out wwwroot/screenshots` invocation, prerequisites, the 5 auto-regenerated screenshots vs manual-capture screenshots, and visual inspection criteria.
- **`US-01 / AC-04`**: Create `.agents/skills/sync-llmtuner/references/verification.md` documenting `dotnet build`, local preview (`dotnet watch --launch-profile http` on port 5299 and alternate port guidance if occupied), and the routes/languages/themes to smoke-test.
- **`US-01 / AC-05`**: Register `.agents/skills/sync-llmtuner/SKILL.md` in `AGENTS.md` as a project skill and confirm every relative file path referenced in `SKILL.md` and `references/*.md` exists in the repository (or in `../../DeskTop/llmtuner`).

#### Dependencies

None (documentation/rules story; `US-02` provides the referenced `scripts/capture.mjs`).

#### Execution Mode

All stories (approved by user).

#### Status

Complete

---

### US-02 — Restore and validate the screenshot capture script (`scripts/capture.mjs`)

As a maintainer syncing showcase screenshots from `llm-tuner`, I want `.agents/skills/sync-llmtuner/scripts/capture.mjs` restored from Git history and validated against the local `llm-tuner` repository in an isolated temporary output directory, so that future sync runs capture reliable screenshots without touching committed assets prematurely.

#### Acceptance Criteria

- **`US-02 / AC-01`**: Restore `.agents/skills/sync-llmtuner/scripts/capture.mjs` from `4c26510~1:.claude/skills/sync-llmtuner/scripts/capture.mjs` (delegating any required code edits per project setup rules if incompatibilities are found).
- **`US-02 / AC-02`**: `node --check .agents/skills/sync-llmtuner/scripts/capture.mjs` exits `0` with no syntax errors, and running without arguments exits non-zero while printing the usage message.
- **`US-02 / AC-03`**: Running `capture.mjs` against `--llmtuner ../../DeskTop/llmtuner` with a disposable temporary `--out` directory either succeeds and writes all 5 expected PNG files (`01-engine-selection.png`, `06-mcp-modal.png`, `cli-01-menu.png`, `cli-05-help.png`, `cli-06-mcp.png`) or reports an exact environment/upstream prerequisite blocker, while leaving `wwwroot/screenshots/` untouched.
- **`US-02 / AC-04`**: `dotnet build` succeeds and `git status` shows no unintended changes to `bin/`, `obj/`, or `wwwroot/screenshots/`.

#### Dependencies

`US-01` (for the `.agents/skills/sync-llmtuner/` directory and documented command).

#### Execution Mode

All stories (approved by user).

#### Status

Complete

---

## Verification Mapping & Evidence

| Story / criterion or change-related regression risk | Test file and test name, or reproducible manual procedure | Observed result and evidence |
| --- | --- | --- |
| `US-01 / AC-01` | Structural audit of `.agents/skills/sync-llmtuner/SKILL.md`: verify frontmatter fields, single-line quoted `description` <= 250 chars, required section order, token/word budget, and `../../DeskTop/llmtuner` path | Passed: `DESC_LEN=159` (<= 250), 482 words total (~440-word body), all 6 required sections in exact order, default path `../../DeskTop/llmtuner` |
| `US-01 / AC-02` | Cross-check every site path and method in `references/content-map.md` against workspace files and `Services/DocumentationDataService.cs` | Passed: verified `Layout/MainLayout.razor`, `GetCommands`/`GetDocSections`/`GetShowcaseSections`/`GetProfileSections`/`GetProfiles`/`GetExecutionModes`, `Pages/*.razor`, `Components/CommandBuilder.razor`, `Components/ProfileComparator.razor`; zero references to removed mockup components |
| `US-01 / AC-03` | Cross-check screenshot filenames in `references/screenshots.md` against `wwwroot/screenshots/` and `scripts/capture.mjs` | Passed: all 5 auto-regenerated and 8 manual PNG filenames match `wwwroot/screenshots/` and `capture.mjs`; documented `node_modules` prerequisite |
| `US-01 / AC-04` | Cross-check commands and ports in `references/verification.md` against `AGENTS.md`, `CLAUDE.md`, and `Properties/launchSettings.json` | Passed: confirmed `dotnet build`, `dotnet watch --launch-profile http` (`5299` / `7154`), alternate port guidance, and Firebase publish path |
| `US-01 / AC-05` | Verify `AGENTS.md` lists `sync-llmtuner` and check every referenced local file exists (`test -f`) | Passed: registered in `AGENTS.md`; `test -f` passed for `SKILL.md`, `references/content-map.md`, `references/screenshots.md`, `references/verification.md`, and `scripts/capture.mjs` |
| `US-02 / AC-01` | Verify `.agents/skills/sync-llmtuner/scripts/capture.mjs` exists and diff against `4c26510~1:.claude/skills/sync-llmtuner/scripts/capture.mjs` | Passed: `diff -u` returned empty (`CAPTURE_DIFF_EMPTY`), restored verbatim |
| `US-02 / AC-02` | Run `node --check .agents/skills/sync-llmtuner/scripts/capture.mjs` (expect exit 0) and `node .agents/skills/sync-llmtuner/scripts/capture.mjs` with no args (expect exit 1 + usage line) | Passed: `node v24.23.0`, `SYNTAX_OK`, `NO_ARGS_EXIT=1` with `Usage: node capture.mjs --llmtuner <path-to-llmtuner-repo> --out <screenshots-dir>` |
| `US-02 / AC-03` | Run `node .agents/skills/sync-llmtuner/scripts/capture.mjs --llmtuner ../../DeskTop/llmtuner --out "$(mktemp -d)"` and inspect generated files + confirm `git diff -- wwwroot/screenshots` is empty | Passed (prerequisite blocker identified): capture exited early (`llm-tuner desktop server exited early (code 1)`) because `../../DeskTop/llmtuner/node_modules` is not installed (`ERR_MODULE_NOT_FOUND: Cannot find package 'systeminformation'`); Chrome, Chromium, and `script` are installed; `wwwroot/screenshots/` untouched |
| `US-02 / AC-04` | Run `dotnet build` and `git status --short` confirming no dirty `bin/`, `obj/`, or `wwwroot/screenshots/` | Passed: `dotnet build` succeeded (0 warnings, 0 errors); `git status --short` clean of `bin/`, `obj/`, and `wwwroot/screenshots/` |
| Regression: `.gitignore` tracking | Run `git check-ignore -v .agents/skills/sync-llmtuner/SKILL.md` (expect not ignored) | Passed: neither `SKILL.md` nor `scripts/capture.mjs` is ignored by `.gitignore` |
