# dopeboy skills

> 🇰🇷 [한국어 README](./README.ko.md)

Agent skills for planning features, refactoring and organizing code. They work in Claude Code and other agents that read skill folders.

| Skill | What it does |
| --- | --- |
| [`feature-analysis`](./skills/feature-analysis/SKILL.md) | Pre-analyzes a feature **before a planning review**: reads policy docs and Figma, decides which source governs each area, lists conflicts between and inside sources, cross-checks existing code policies, and publishes one artifact with three tabs (planning review, developer notes, clickable scenario demo). Works for frontend and backend roles. |
| [`feature-strategy`](./skills/feature-strategy/SKILL.md) | Plans a large, design-heavy feature as "big flow first, details incrementally": requirements on the story, a sub-task roadmap, then one sub-task at a time with a **human check before every commit**. Includes a mock strategy for when the API contract isn't ready. |
| [`fowler-refactor`](./skills/fowler-refactor/SKILL.md) | Applies Martin Fowler's refactoring catalog. It interviews you, proposes a Before/After plan, and changes code only after you approve, with **zero breaking changes** to existing callers. |
| [`code-organizer`](./skills/code-organizer/SKILL.md) | Reorders imports and hook/state/ref/effect declarations in React/TypeScript code **without changing logic**. |

## Getting started

The plugin is named `dopeboy0608-skills`. Setup, update and removal steps are in the repository wiki, on the page "Install". Development notes are on the page "Development".

## Using the skills

`feature-analysis`, `feature-strategy` and `fowler-refactor` run only when you call them by name. You can also ask `code-organizer` to organize imports or reorder hooks.

- **feature-analysis**: pass policy-doc and design links. It asks once about your role, which source governs each area and whether to read the codebase. It stops at the review and does not start implementation.
- **feature-strategy**: story requirements, then a sub-task roadmap, then one sub-task at a time. Tracker writes happen only when you approve them.
- **fowler-refactor**: a short interview, a proposal report, and code changes only after your approval. Public signatures and call sites are preserved.
- **code-organizer**: code only moves; logic and comments stay as they are.

## AI workflow setup

Since 1.6.0 the project setup skills are not part of this plugin. They live as one local skill in the separate repository `ai-workflow-template` by the same author.

## Credits

- Martin Fowler, *Refactoring: Improving the Design of Existing Code (2nd Edition)*, Addison-Wesley, 2018.
- The interview pattern is inspired by Matt Pocock's `grill-me` (MIT).

> This project is an independent community tool. It is not affiliated with or endorsed by Martin Fowler or Pearson Education.

## License

[MIT](./LICENSE) © YongKyu Kim
