# Development guide

How to change and test the skills in this repository. The repository is the single source of truth for `ai-workflow-init` and `ai-workflow-setup`; no external template repository is used. Korean version: [DEVELOPMENT.ko.md](./DEVELOPMENT.ko.md).

## Layout

- `plugins/dopeboy0608-skills/` — the plugin itself: `.claude-plugin/plugin.json` (manifest and version), `skills/<name>/SKILL.md` and the English references. Only this folder is the plugin's source (`marketplace.json` points to it), so the directory review reads only this folder. Keep it small and keep docs, translations and CI out of it.
- `docs/ko/skills/<name>/SKILL.ko.md` — the Korean translation of every skill, for humans (not loaded at run time).
- `plugins/dopeboy0608-skills/skills/ai-workflow-init/references/` — templates and fragments (`core/`, `strategies/`, `trackers/`, `project-skills/`). Only the fragment of a **selected** option may influence the generated files.
- `plugins/dopeboy0608-skills/skills/ai-workflow-setup/references/` — scaffold, quality tools, CI, and per-strategy hooks.
- `.claude-plugin/marketplace.json` — the marketplace entry; its `source` is the plugin folder above.

## Test with the sandbox pack

The local test pack is **kept as the maintenance test strategy**: it lets you run the skills against a blank project without installing the plugin. `_sandbox-pack/` itself is git-ignored (it is generated). Rebuild it from the repo root with:

```bash
rm -rf _sandbox-pack/.claude/skills
mkdir -p _sandbox-pack/.claude/skills
cp -R plugins/dopeboy0608-skills/skills/ai-workflow-init plugins/dopeboy0608-skills/skills/ai-workflow-setup plugins/dopeboy0608-skills/skills/feature-strategy plugins/dopeboy0608-skills/skills/feature-analysis _sandbox-pack/.claude/skills/
# first time only: write _sandbox-pack/README.txt with the steps below, as a reminder
```

```bash
mkdir ~/tmp/aiw-test && cd ~/tmp/aiw-test && git init
cp -R <repo>/_sandbox-pack/.claude .           # an EMPTY directory each time
# open a NEW Claude Code session here, then run /ai-workflow-init and /ai-workflow-setup
```

Always re-run the rebuild command after editing anything under `plugins/dopeboy0608-skills/skills/`, and use a fresh directory for every scenario (re-runs are a scenario of their own).

To check the plugin install path instead, use a local marketplace or `claude --plugin-dir <repo>/plugins/dopeboy0608-skills` and confirm the namespaced commands (`/dopeboy0608-skills:ai-workflow-init`).

## Scenario checklist (copy into the PR description)

Frontend is the supported focus; backend and full-stack are best effort and not a merge condition.

- [ ] Strategy: `feature-strategy` / `speckit` / none is not offered on a frontend-only stack
- [ ] Tracker: GitHub / none / other — no trace of the unselected ones in `CLAUDE.md`, `issue-start`, or setup output
- [ ] Document language: English and Korean (the headings and `issue-start` follow the choice)
- [ ] Re-run `/ai-workflow-init` in an initialized project (no repeated interview, nothing overwritten)
- [ ] Decline at the preview and at each setup approval (nothing is written or run)
- [ ] `/ai-workflow-setup` order: generator → install → quality tools → CI → directories → tools
- [ ] No leftover `{{slot}}` in any generated file
- [ ] `SKILL.md` and `SKILL.ko.md` agree; the sandbox pack was re-synced before testing
- [ ] `plugin.json` version raised according to the rules below

## Structure validation

CI (`.github/workflows/validate.yml`) checks `plugin.json`, that `marketplace.json` points to `plugins/dopeboy0608-skills`, that the plugin folder has no `.ko.md` file and stays under 280 KB of text, that every listed skill has `SKILL.md` and a translation in `docs/ko/skills/<name>/SKILL.ko.md` with a matching frontmatter `name` and a `description` in `SKILL.md` (a `SKILL.ko.md` that has no frontmatter is accepted; if it has one, its `name` must match), that no skill folder is missing from the manifest, that `marketplace.json` has the same version and plugin name and both READMEs list every skill, that the marker version in `ai-workflow-init` equals the plugin version, that `_sandbox-pack` is not tracked, and that no image, font, script or archive file (and no `icon` in `plugin.json`) is in the repository, since the directory review cannot check them, on every pull request and on pushes to `master`; the scenario checklist lives in this guide and the PR template links to it. To run the same check locally, copy the `run:` step out of that workflow file and run it from the repo root.

## Version rules

- Changing an existing skill (content under `SKILL.md` or `references/`) → **patch**.
- Adding a new skill → **minor**. Changes during the first publishing period of a new skill count as part of adding it.
- Breaking changes → **major**, only when the maintainer asks for it in the PR.
- Docs, scripts, or CI only → no version change.

The generated `CLAUDE.md` marker (`<!-- ai-workflow: version=… -->`) carries the skill version that produced it; keep it equal to `plugin.json` when skill content changes.
