# dopeboy skills

> 🇰🇷 [한국어 README](./README.ko.md)

Agent skills for planning features, refactoring and organizing code. They work in **Claude Code**, **OpenCode**, **Cursor**, **Codex**, **Windsurf**, and any agent that supports the [skills.sh](https://skills.sh) format.

| Skill | What it does |
| --- | --- |
| [`feature-analysis`](./skills/feature-analysis/SKILL.md) | Pre-analyzes a feature **before a planning review**: reads policy docs and Figma, decides which source governs each area, lists conflicts between and inside sources, cross-checks existing code policies, and publishes one artifact with three tabs (planning review, developer notes, clickable scenario demo). Works for frontend and backend roles. |
| [`feature-strategy`](./skills/feature-strategy/SKILL.md) | Plans a large, design-heavy feature as "big flow first, details incrementally": requirements on the story, a sub-task roadmap, then one sub-task at a time with a **human check before every commit**. Includes a mock strategy for when the API contract isn't ready. |
| [`fowler-refactor`](./skills/fowler-refactor/SKILL.md) | Applies Martin Fowler's refactoring catalog. It interviews you, proposes a Before/After plan, and changes code only after you approve, with **zero breaking changes** to existing callers. |
| [`code-organizer`](./skills/code-organizer/SKILL.md) | Reorders imports and hook/state/ref/effect declarations in React/TypeScript code **without changing logic**. |

Korean translations of each skill are kept in the [wiki](https://github.com/dopeboy0608/skills/wiki/) as one page per skill (`<skill-name>`), outside the plugin. They are for humans; agents only read `SKILL.md`.

---

## Install

Pick **one** of the two methods. If you install both in Claude Code, every skill shows up twice.

### Claude Code (plugin)

```bash
claude plugin marketplace add dopeboy0608/skills
claude plugin install dopeboy0608-skills
```

Or inside a session: `/plugin marketplace add dopeboy0608/skills`, then `/plugin install dopeboy0608-skills`, then `/reload-plugins`. In one step: `/plugin install dopeboy0608-skills --marketplace dopeboy0608/skills`.

Plugin skills are namespaced: they show up and run as `/dopeboy0608-skills:feature-analysis`, `/dopeboy0608-skills:feature-strategy`, `/dopeboy0608-skills:fowler-refactor` and `/dopeboy0608-skills:code-organizer`.

### Any agent (npx)

Works with Claude Code, OpenCode, Cursor, Codex, Windsurf and more. Requires **Node.js >= 22.20.0** (`nvm install 22 && nvm use 22`).

```bash
# Interactive: pick skills and agents (installs into the current project)
npx skills@latest add dopeboy0608/skills

# Global: available in every project
npx skills@latest add dopeboy0608/skills -g

# A single skill
npx skills@latest add dopeboy0608/skills --skill fowler-refactor

# A specific agent
npx skills@latest add dopeboy0608/skills --skill code-organizer --agent opencode
```

Skills installed this way run as `/feature-analysis`, `/feature-strategy`, `/fowler-refactor` and `/code-organizer`. In Claude Code, restart the session or run `/reload-skills` after installing.

### Update

```bash
# Plugin
claude plugin marketplace update dopeboy-skills
claude plugin update dopeboy0608-skills

# npx
npx skills@latest update
```

### Uninstall

```bash
# Plugin
claude plugin uninstall dopeboy0608-skills
claude plugin marketplace remove dopeboy-skills

# npx
npx skills@latest remove fowler-refactor
npx skills@latest remove --global code-organizer
```

---

## feature-analysis

```
/feature-analysis <links…>                     # npx
/dopeboy0608-skills:feature-analysis <links…>  # Claude plugin
```

It does **not** auto-trigger. Pass policy-doc and design (Figma) links.

- Asks once up front: role (FE / BE / both), which source governs each area (spec vs design), and whether to reference the codebase (base branch, starting point).
- Lists conflicts between sources and inside the design (columns or copy pasted from an earlier screen), UI-flow problems, and conflicts with existing code policies, each with a screenshot or verbatim quote as evidence.
- Publishes one artifact with three tabs: **planning review** (for the whole room), **developer** notes (with Markdown export), and a clickable **scenario demo** that uses the design's tokens.
- It stops at the review: it does not plan or start implementation. The agent finds facts; the meeting decides.

---

## feature-strategy

```
/feature-strategy                     # npx
/dopeboy0608-skills:feature-strategy  # Claude plugin
```

It does **not** auto-trigger. Call it explicitly with the command above.

- **Phase A, story pre-definition**: design → requirements doc (screen layout, FRs, fields, policies, open questions) in the story body.
- **Phase B, sub-task planning**: cross-check the story against the code, run question rounds, then write the roadmap and sub-task docs locally (`docs/feature/<base>/<base>.md` plus `sub-tasks/NN. <title>.md`). It then asks whether to create the sub-tasks in your tracker; the default is no.
- **Phase C, per-sub-task build**: implement one sub-task, stop before commit for your check, then refine the next one.
- The agent gathers facts; you make the decisions. Existing components are replaced, never edited, so rollback is one line.
- Issue-tracker writes (issues, sub-issues, labels; Jira, Linear, ...) happen only when you approve them each time, separately from approving the roadmap.

---

## AI workflow setup (moved)

Since 1.6.0 the `ai-workflow-init` and `ai-workflow-setup` skills are no longer part of this plugin. They are now one local skill in [ai-workflow-template](https://github.com/dopeboy0608/ai-workflow-template): create a repository from that template, check it out, and run `/ai-workflow-setup`. Its `issue-start` skill hands large tasks to `feature-strategy` from this plugin.

---

## fowler-refactor

Invoke it explicitly:

```
/fowler-refactor                     # npx
/dopeboy0608-skills:fowler-refactor  # Claude plugin
```

It does **not** auto-trigger. Casual requests like "clean this up" or "refactor this" will not start it; call it explicitly.

1. **Interview** (`grill-me` style): one question at a time, each with a recommended answer, until the target, the smell, and the constraints are clear.
2. **Pattern mapping**: picks patterns from the Fowler catalog (Extract Function, Decompose Conditional, Split Phase, Replace Conditional with Lookup Table, and more).
3. **Proposal report**: a Before/After design with compatibility guarantees, written before any code is touched.
4. **Feedback loop**: code changes only after your explicit approval.
5. **Safe application**: runs type-check and lint, then the formatter on modified files.

Every proposal preserves public signatures, props, and return types, all existing call sites, and observable runtime behaviour.

Pattern catalog: [English](./skills/fowler-refactor/references/fowler-patterns.md) · [한국어](https://github.com/dopeboy0608/skills/wiki/fowler-refactor-patterns)

> Migrating from `dopeboy0608/fowler-refactor-skill`? The skill is now named `fowler-refactor`, so the command is `/fowler-refactor`. Remove the old one with `npx skills@latest remove fowler-refactor-skill`.

## code-organizer

```
/code-organizer                     # npx
/dopeboy0608-skills:code-organizer  # Claude plugin
```

You can also ask "organize imports" or "reorder hooks".

- **Imports**: external packages → app infrastructure (router/store/API) → feature modules → shared components → constants/types/assets. The skill maps these groups to your project's own path aliases. If you already use an import-order lint rule, it follows that rule instead.
- **Component body**: router/store/context → hooks/queries → state → refs → shared memos/handlers → `useLayoutEffect` → `useEffect`.
- Code only moves. Logic, the order of names inside imports, and comments stay exactly as they are.

---

## Credits

- Martin Fowler, *Refactoring: Improving the Design of Existing Code (2nd Edition)*, Addison-Wesley, 2018 · [refactoring.com](https://refactoring.com/catalog/)
- The interview pattern is inspired by Matt Pocock's [`/grill-me`](https://github.com/mattpocock/skills) (MIT).

> This project is an independent community tool. It is not affiliated with or endorsed by Martin Fowler or Pearson Education.

## License

[MIT](./LICENSE) © YongKyu Kim
