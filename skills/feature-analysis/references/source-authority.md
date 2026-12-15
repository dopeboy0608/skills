# Source authority

Which source has the final say differs by company and by team.
So authority is set **per area**, not per document.

## Areas

| # | Area | Examples |
|---|---|---|
| A1 | Policy & business rules | validation, status transitions, permissions, limits, calculation formulas |
| A2 | Screen structure & flow | which screens exist, entry points, step order, modal vs page |
| A3 | Columns, fields & copy | column set and order, labels, toast/alert/modal text, formats |
| A4 | Data & API | fields, types, enums, who computes what |
| A5 | Scope & schedule | what is in this release, what is deferred |

## Presets

| Preset | A1 | A2 | A3 | A4 | A5 | Fits |
|---|---|---|---|---|---|---|
| **Spec + design detail** (FE / both default) | Spec | Design | Design | Spec | Spec | High-level spec in a wiki, concrete screens in the design file. Where the design is more specific than the spec, the design's detail is the reading |
| **Spec only** (BE default) | Spec | Spec | Spec | Spec | Spec | The spec is the contract; the design is a reference |
| **Custom** | ask | ask | ask | ask | ask | Anything else |

Show the user which of their links falls under "Spec" and which under "Design" before asking. If a link is neither (meeting notes, Slack thread), treat it as supporting material.

## When sources disagree

- Never pick silently. Every disagreement becomes an item in the **"Source conflicts"** section.
- Each item shows both values side by side with evidence, names the governing source for that area, and states the **default reading** = the governing source's value.
- Staleness. Compare dates before giving a default reading:
  - If the user chose "newer source governs where they differ", the default reading is the newer source's value, area by area.
  - Otherwise, when the governing source is visibly older than the other (last-modified date, or the design has a dated review/"ready" log after the spec's date), keep the governing source's value as the default but mark the item **"default may be stale"** and show both dates. A stale spec that describes a different screen structure is itself a decision item (which document is current), listed first.
  - Never switch silently. Either way the item stays in the list for the meeting.
- Disagreements inside one design file (screen vs screen) are a separate section: "Design consistency" (see SKILL.md Phase 3).
