---
name: ai-workflow-setup
description: Set up the development environment for a project initialized with ai-workflow-init — detects frontend/backend/full-stack, runs the project scaffolding CLI (e.g. Vite, Next.js) after approval, adds missing directories, syncs CLAUDE.md commands and tech stack, and checks required tools (gh CLI when the tracker is GitHub, dopeboy0608-skills plugin when the stack or strategy needs it). Safe to re-run and can run standalone. Recommended for first-time adopters of an AI workflow. Use only when invoked explicitly via /ai-workflow-setup.
disable-model-invocation: true
---

# AI Workflow Setup

Turn the rule documents into a working development environment. Run it after `ai-workflow-init`, or on its own in a project that already has `CLAUDE.md` with the `ai-workflow:` marker. Safe to re-run: existing directories and files are never overwritten or moved (they change only through edits you approved: the generator, dependency and quality-tool steps 2–2c, step 3b and the strategy hook).

> **Explicit invocation only.** Run only when the user calls `/ai-workflow-setup`.
>
> **Recommended for** people adopting an AI workflow for the first time.

Scaffold references are in this skill's `references/scaffold/` (`fe-scaffold.md`, `be-scaffold.md`), quality tool options in `references/quality-tools.md`, CI template in `references/ci-workflow.md`; per-strategy setup hooks are in `references/strategy-hooks.md`. Never clone, fetch, or link an external template repository.

## Steps

**Numbering.** The banner numbers are only for the user; this file refers to its own sections by their headings ("step 3" below means section 3). Mapping: sections 0–1 → Step 1/8, section 2 → Step 2/8, 2b → Step 3/8, 2c → Step 4/8, 2d → Step 5/8, sections 3 and 3b → Step 6/8, section 4 → Step 7/8, section 5 → Step 8/8. The approval prompt of 3b is shown as part of Step 6/8.

Ask for confirmation between steps. Write all user-facing text in the language of the project's `CLAUDE.md` (`lang=` in the marker when present). Start with a one-line banner that lists the steps (read choices → CLI → dependencies → quality tools → CI → directories → tools and strategy hook → report), numbered "Step n/8" as you go (one number per item of that list: 0–1 → 1/8, 2 → 2/8, 2b → 3/8, 2c → 4/8, 2d → 5/8, 3 and 3b → 6/8, 4 → 7/8, 5 → 8/8), so prompts are not mistaken for errors. Do not narrate internal steps such as reading references.

**Prompt format** (use it for every approval question in every step, so the steps look the same each time; translate the labels):

```
### Step 2/8 · Install a development environment
What this does in one sentence, and what it does NOT do.

1. Vite + React (npm)
2. Rsbuild + React (pnpm)  ← recommended
3. Next.js
4. Skip (I will set it up myself)

Command: `pnpm create rsbuild@latest`
Creates: package.json, rsbuild config, src/ entry files
> Run option 2 now? (yes / pick another / skip)
```

Always show: step title, one-sentence purpose, the choices (or the single proposed action), the exact command, what will be created or changed, and a closing one-line question. Mark the recommended choice with `← recommended`. Keep each prompt under ~12 lines.

### 0. Read the project's choices
Read `CLAUDE.md`. The marker `<!-- ai-workflow: version=… strategy=… tracker=… stack=… lang=… -->` gives the strategy, tracker, stack, and document language. If the file or marker is missing, tell the user to run `/ai-workflow-init` first (or ask for the four values (strategy, tracker, stack, document language) and continue if they insist). Do not edit `CLAUDE.md` or `docs/` except in step 3b and where a strategy hook in step 4 says to.

### 1. Judge the stack
Use `stack=` from the marker; if absent or unclear, ask "frontend, backend, or full-stack?".

### 2. Development environment install via a project generator CLI (approval required)
This step **installs a development environment**: a generator CLI creates the manifest (`package.json`), bundler/framework config, source entry files, and may install dependencies. It is different from step 3, which only creates empty folders. Say this in one sentence when you introduce the step, and title the prompt "Install a development environment (project generator)", not "scaffolding".
- If the project already has a manifest (`package.json`, `pyproject.toml`, `go.mod`, ...) or source folders, show what exists and skip the CLI. **Check that it is complete before treating it as done**: a manifest without a lockfile or `node_modules/`, or without an entry/source file, may be the leftover of an interrupted run. In that case say so, do not re-run the generator over it, and offer step 2b (install) and a choice between repairing by hand or starting a new generator run in a temp directory.
- Otherwise, offer the options that fit the tech stack in `CLAUDE.md` as a short numbered list, recommend one, and always include "skip (I will set it up myself)". For a frontend or the frontend part of full-stack:
  1. Vite (React/TS template): `npm create vite@latest` (the project's package manager may differ)
  2. Rsbuild with **pnpm**: `pnpm create rsbuild@latest`
  3. Next.js: `npx create-next-app@latest`
  
  For a backend, if the framework is not decided, ask once which one (or skip) and do not guess a generator command; otherwise offer the framework's own generator (for example `nest new`) or skip. Prefer the package manager already named in `CLAUDE.md`; check that `pnpm` exists (`command -v pnpm`) before offering option 2 and say how to install it if missing, without installing it.
- The prompt shows the recommended option's exact command. If the user picks another option, show that command and what it will create and ask "Run it now?" again. Run a generator only after a yes.
- **Generating in a temp directory** (the usual case: after `ai-workflow-init` the project already holds `CLAUDE.md`, `docs/` and `.claude/`, which most generators refuse): create the directory with `mktemp -d` (outside the project and outside this skill's folder), `cd` into it, and pass the generator only a relative name such as `app`. Before merging, list the result (`ls -A "<tmp>/app"`) and confirm it is under that temp directory; if it landed anywhere else, stop and tell the user where it went. Never write generator output into the skill or plugin folder.
- **Merging a temp-directory result**: copy only files that do not exist yet. Never overwrite. Special cases: `.gitignore` is merged by **adding the generator's missing lines** to the existing file (show the added lines first); an existing `README.md` or `AGENTS.md` is kept and the generator's version is only mentioned. Leave the generator's sample code (`src/App.tsx`, entry files, styles) untouched and do not move it into the directory layout; just tell the user it exists. Do not copy `node_modules/` (or other install output); step 2b installs in the project. After the merge, `cd` back to the project root, tell the user the temp directory path and that it can be deleted. If a copy is refused or the user stops, report the temp directory path and the steps still left, and stop. A user who declines, or a stack with no CLI, simply skips this step.
- Create directories **only after** this step; creating them first conflicts with what the CLI generates. If the CLI refuses a non-empty directory (because of `CLAUDE.md`, `docs/`, `.claude/`), use the temp-directory flow above, or let the user decide; never delete the existing files.

### 2b. Install dependencies (separate approval)
If step 2 was skipped and the project has no manifest, skip 2b and 2c: say that dependencies and quality tools need a manifest, and that re-running `/ai-workflow-setup` after the user creates one is safe.
Right after the generator, ask separately: "Install dependencies now (`<pm> install`)?" with the package manager from `CLAUDE.md` or the generator choice. Run it only after a yes. Expected result: a lockfile (`pnpm-lock.yaml`, `package-lock.json`, ...) appears and `node_modules/` fills; check that `node_modules` is git-ignored and tell the user to commit the lockfile. If any other tracked file changed (`package.json`, config), show the diff. If the user declines, say that dev/build commands will not work until they install.

### 2c. Formatter, linter and test tools (separate approvals)
Follow `references/quality-tools.md`. **Detect existing tools first** (`biome.json`, `.eslintrc*`/`eslint.config.*`, `.prettierrc*`, `vitest`/`jest` in the manifest, existing `lint`/`test` scripts): keep what the project already uses, do not offer a replacement (except in the generator case below), and only offer the missing kind (for example a test runner when a linter exists). If the init interview already recorded a choice in `CLAUDE.md`, install that; but when the generator itself added a tool of the same kind that differs from the recorded choice (for example ESLint or oxlint with a `lint` script while `CLAUDE.md` says Biome), show both and ask once: replace it (remove the generator's tool, install the recorded one, rewrite the `lint` script) or keep it and update `CLAUDE.md` in step 3b. Never leave both installed. If `CLAUDE.md` records no choice, recommend the stack's defaults. These tools are what lets the rules in `CLAUDE.md` (format/lint after coding, run tests, TDD) actually run. Declining is fine: say which rule cannot be followed yet.

### 2d. CI workflow (approval required)
Follow `references/ci-workflow.md`: one GitHub Actions file that runs the scripts that exist (lint, typecheck, test, build) on pull requests. Needs a GitHub remote (any tracker); skip if the remote is not GitHub or the project has no scripts yet.

### 3. Add missing directories (folders only, no installation)
Say plainly that this step only creates empty folders (leaf folders get a `.gitkeep`); it installs nothing and creates no code files.
- Show what already exists (including what the CLI created).
- Frontend → `references/scaffold/fe-scaffold.md` (ask once which domain folders under `features/` to start with; an empty answer creates no domain folders); backend → `be-scaffold.md`; full-stack → show both and ask which layout goes where (for example `frontend/` and `backend/`, or the repository's existing split).
- Ask "Add this structure on top?". If yes, create **only the directories that do not exist yet**, each leaf directory with a `.gitkeep` (a parent that already holds one needs none). Never overwrite or move existing files and never create code files. Create the optional domain-only subfolders only when needed, as the reference says. Declining or "another structure already exists" skips the step.

### 3b. Sync the documents with what now exists
`ai-workflow-init` may have left "not decided yet" sentences. After steps 2–3, show the user a short before/after for these, and for any tool choice changed in step 2c, and write them only after approval; change nothing else in the documents:
- `CLAUDE.md` "Commands": real commands from `package.json` scripts (or the stack's equivalent), including the scripts added in step 2c; say plainly which of lint/format/test still do not exist instead of inventing them.
- `CLAUDE.md` "Tech stack" and "Directory structure", and the matching lines of `docs/ARCHITECTURE.md`: what the CLI and the scaffold actually produced.
- **Check `.gitignore`:** scaffolding CLIs may rewrite it. Confirm the `docs/history/*` lines from init are still there and re-add only the missing lines. Note that the CLI may also have created its own `README.md`; mention it and leave it as is.

### 4. External dependencies (only what the choices need)
- **`dopeboy0608-skills` plugin** (provides `code-organizer` and `fowler-refactor` for frontend and full-stack projects, and `feature-strategy` when selected; a backend-only project with another strategy needs none of them, so skip this item): check first whether the skills are present locally (`.claude/skills/code-organizer`, `.claude/skills/fowler-refactor`, and `.claude/skills/feature-strategy` when selected, or the same under `~/.claude/skills/`); if they are, treat the requirement as met and do not mention the plugin. A plugin install cannot be checked programmatically, so only when the local folders are missing, ask. If missing, give the install steps (`/plugin marketplace add dopeboy0608/skills`, `/plugin install dopeboy0608-skills`, `/reload-plugins`) but do not run them. Without it the `/code-organizer` rules in `CLAUDE.md` (frontend and full-stack) cannot apply, and the `feature-strategy` large-task path (if selected) does not work.
- **Strategy hook**: run the section of `references/strategy-hooks.md` that matches the marker's `strategy=` (and no other). It covers `speckit` (the user installs the CLI and runs `specify init` themselves; this skill shows the commands, waits for the user to say they are done, detects the result, then continues; the one-time `AGENTS.md` sync stays approval-based), a custom skill (guidance only, nothing is run), and `feature-strategy` / `none` (nothing extra).
- **Tracker `none`**: nothing to check; do not run `gh` and do not mention it.
- **Tracker `custom:<name>`**: do not install or run anything. Tell the user that <name> must be reachable from Claude (a connector, its CLI, or pasted tickets) and that they set it up themselves.
- **Tracker `github`** (only then): check `command -v gh`; if missing, tell the user how to install it and let them do it. Do not inspect the user's `gh` sign-in state; if a later `gh` command fails, report the error and tell the user to fix their `gh` setup themselves. Optionally check that `git remote` points to GitHub.
  - **Labels**: the workflow uses `bug`, `feature`, `chore`, `docs`, `in-progress`. With a GitHub remote and a working `gh`, run `gh label list` (read only; if it fails, say so and treat the labels as pending) and show which of the five are missing. Do **not** create labels yourself: print one `gh label create <name> --color <hex> --description "<text>"` line per missing label for the user to run (in Claude Code they can prefix a command with `!`), then ask with two options, `1. Done, check and continue` / `2. Skip for now` (the same wait-and-detect prompt as in `strategy-hooks.md`). After `1`, run `gh label list` again: continue when all five exist; otherwise say which are still missing and ask again (at most 3 checks, then recommend skipping). Skipping is recorded in the report as pending; the workflow still works, only the `in-progress` label step of `issue-start` is skipped. Never edit or delete existing labels. Without a remote, skip and say so.
- An interview-style plugin such as `grill-me` is optional; mention it in one line, never required.

### 5. Report
Short summary: stack judged, CLI run/skipped, directories added/skipped, dependency status, and whether the selected strategy's requirement is met (say plainly if the large-task path will not work yet and why), and the next action (for example: "Start work with `/issue-start` and the issue number, ticket key or task description, depending on the tracker"). Mention only the selected strategy.

## What this skill does not do

- Run anything without approval, install plugins or tools on the user's behalf, or overwrite existing files.
- Commit, push, or open PRs.
- Change the strategy or tracker (that is done by editing the affected `CLAUDE.md` sections together, as its "Not automatic" rule describes, on the user's request).
