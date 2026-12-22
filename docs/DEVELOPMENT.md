# Development guide

How to change and test the skills in this repository. Korean version: [DEVELOPMENT.ko.md](./DEVELOPMENT.ko.md).

## Layout

- `skills/<name>/SKILL.md` — the skill loaded at run time, with its English references.
- The repository root is the plugin's source (`marketplace.json` has `source: "./"`), so the directory review reads **every tracked file**. Keep the repository small: translations and planning notes do not live here.
- Korean translations: the repository [wiki](https://github.com/dopeboy0608/skills/wiki), one page per skill named `<skill-name>` (plus `fowler-refactor-patterns`). Update the page when the skill changes.
- `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json` — plugin manifest, version and marketplace entry.

## Test with the sandbox pack

The local test pack is **kept as the maintenance test strategy**: it lets you run the skills against a blank project without installing the plugin. `_sandbox-pack/` itself is git-ignored (it is generated). Rebuild it from the repo root with:

```bash
rm -rf _sandbox-pack/.claude/skills
mkdir -p _sandbox-pack/.claude/skills
cp -R skills/feature-strategy skills/feature-analysis skills/fowler-refactor skills/code-organizer _sandbox-pack/.claude/skills/
# first time only: write _sandbox-pack/README.txt with the steps below, as a reminder
```

```bash
mkdir ~/tmp/skills-test && cd ~/tmp/skills-test && git init
cp -R <repo>/_sandbox-pack/.claude .           # a fresh sample project each time
# open a NEW Claude Code session here, then run the skill you changed, for example /feature-strategy
```

Always re-run the rebuild command after editing anything under `skills/`, and use a fresh directory for every scenario (re-runs are a scenario of their own).

To check the plugin install path instead, use a local marketplace or `claude --plugin-dir <repo>` and confirm the namespaced commands (`/dopeboy0608-skills:feature-strategy`).

## Scenario checklist (copy into the PR description)

- [ ] The changed skill was run on a small sample project, including its approval points
- [ ] Declining an approval writes and creates nothing
- [ ] `SKILL.md` and its Korean wiki page agree; the sandbox pack was re-synced before testing
- [ ] `plugin.json` version raised according to the rules below

## Structure validation

CI (`.github/workflows/validate.yml`) checks `plugin.json`, that `marketplace.json` has `source: "./"`, that no `.ko.md` file is under `skills/`, that the repository stays under 280 KB of text (the directory review must be able to scan all of it), that every listed skill has `SKILL.md` with a matching frontmatter `name` and a `description`, that no skill folder is missing from the manifest, that `marketplace.json` has the same version and plugin name and both READMEs list every skill, that `_sandbox-pack` is not tracked, and that no image, font, script or archive file (and no `icon` in `plugin.json`) is in the repository, since the directory review cannot check them, on every pull request and on pushes to `master`; the scenario checklist lives in this guide and the PR template links to it. To run the same check locally, copy the `run:` step out of that workflow file and run it from the repo root.

## Version rules

- Changing an existing skill (content under `SKILL.md` or `references/`) → **patch**.
- Adding a new skill → **minor**. Changes during the first publishing period of a new skill count as part of adding it.
- Breaking changes → **major**, only when the maintainer asks for it in the PR.
- Docs, scripts, or CI only → no version change.
