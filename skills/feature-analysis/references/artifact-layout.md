# Artifact layout

One self-contained HTML page, three tabs. Tab state may be remembered in `localStorage` (wrapped in try/catch); the page must render fine without it.
If the host has its own artifact design guidance (page contract, theming, allowed CDNs), follow it — this file only adds what this skill needs.

## Readability rules (apply everywhere: body, captions, callouts, Q&A boxes)

- **One sentence per line.** Never run several sentences together in one paragraph. In HTML use `<br>` or block elements.
- If one sentence is long, break again at clause boundaries (after a comma).
- Numbered or bulleted items are always one per line (`<ol>`/`<ul>`), never inline "① … ② …".
- Short sentences, plain words. In the planning-review tab, no code identifiers.

## Header (above the tabs)

- Feature name, analysis date, mode (Full / Approximate), and the artifact's id or file path (so a re-run can find and update it).
- Sources: each link with title, kind (Spec / Design / Supporting), last-modified when known.
- Authority preset as a small table (area → governing source).
- Code base: repo, ref and commit short hash — or "code not referenced".
- No clickable count row above the tabs. Counts live on each tab's filter chips (see "Navigation and filtering"). A one-line plain-text summary ("open 9 · decided 22 · BE 11") is fine.

## Item card (the unit of every finding)

```
[ID] Title                                    [tag: who answers — Planning / Design / BE / FE]
What we found.                 ← one sentence per line
Why it matters.                ← impact: what breaks or stays ambiguous
Options / default reading.     ← default = governing source's value
[evidence: screenshot(s) with caption, or quote + deep link]
[→ demo step N]                ← link into the demo when the item appears there
```

- IDs are stable across re-runs: `D` decision, `C` source conflict, `G` design consistency, `F` UI flow, `P` existing policy conflict, `X` counterpart-team question, `N` needs confirmation (a fact to verify that no team owns yet).
- If the project already numbers these questions (e.g. `Q3`, `B2` in a feature doc), keep those numbers as the card ID instead of renumbering.
- On a re-run after decisions were made, every card gets a status: **decided** (what was decided, in a "Decided" box) or **open** (the direction taken for now + what is still open, in an "Open" box). Decided cards drop the options box. A status chip filter (Open / Decided) joins the chip bar.
- Severity marker only for items that block implementation (red border). Don't color everything.
- Group cards by **who must answer** inside each section when there are more than ~6.

## Tab 1 — Planning review (for non-developers)

Sections, in order (all always present; empty → "No issue found" + reason):

1. **Intent** — one sentence: why this feature exists. Then a 3–6 line feature summary.
2. **Decisions needed** (`D`) — questions only the planner/designer can answer, each with options and a default.
3. **Source conflicts** (`C`) — spec vs design, two values side by side, governing source named.
4. **Design consistency** (`G`) — columns/copy differing between screens; main screen named; "likely pasted from an earlier screen" where it fits.
5. **UI flow** (`F`) — dead ends, contradicting states, same action with different results.
6. **Conflicts with how it works today** (`P`, plain-language version) — only the ones a planner can act on, without code terms.
7. **Needs confirmation** (`N`) — facts to verify that no team owns yet; each says what would settle it and who can. Guesses and unverified suspicions from every pass land here.

## Tab 2 — Developer

Top: an **Export as Markdown** button that copies sections 1–6 as plain Markdown, so the notes can go into a ticket, a doc or another tool. Do not tailor it to any one tool's format and do not name a follow-up skill.

1. **Screen layout** — per flow: `# / flow / entry point / key screens & components / outcome`.
2. **Functional requirements** — `FR-NN` table per flow.
3. **Data & fields** — per screen: field, display/edit per mode, format, source field (if known). API-driven: `API field / type / nullable / UI field / transform / default or enum`; unknown cells say "not stated".
4. **Policies & exceptions** — validation priority table (rank / condition / message title / body, copy verbatim), cascading rules.
5. **Open questions** — every open `D`, `C`, `G`, `F`, `P`, `X`, `N` item ID with one line, so the list survives the export.
6. **Questions for the counterpart team** (`X`) — BE for an FE user, FE for a BE user; for a user in both roles, questions for any team the user does not own (or "No counterpart question — user owns both sides"). Full cards, never one-line rows:
   - what the screen needs from the other side, as numbered sub-questions (one answerable question each);
   - how the screen behaves today until it is answered (temporary rule, mock, placeholder field);
   - why it matters (what breaks or stays wrong if the answer differs);
   - links to the review cards and screens it belongs to, and evidence (screenshot, API type `path:line`).
   Sources: API fields the design needs but the contract lacks, server-side validation the screen relies on, data the screen must receive, anything marked "server decides". Collect them even when no counterpart repo was given — they come from the code pass and the design pass. If none, write "No counterpart question" + reason.
   These cards are counted on the Developer tab's chip row (section and status chips).
7. **Existing policy conflicts** (`P`) — with `path:line`, see code-pass.md.
8. **Impact** — files/modules (new / modified), shared components touched, role-specific view (FE: screens, state, components, validation location; BE: endpoints, DTOs, domain rules, state transitions, data integrity).
9. **Screens to check** — menu / URL path / evidence.
10. **Edge cases** — empty, null, concurrent edits, partial failure, retry, cancel, permission.

No work split, task list or implementation plan — that belongs to whatever happens after the review.
Keep stable IDs (`D1`, `FR-01`, `P3`), verbatim UI copy and `path:line` evidence: they are what makes the notes easy to pick up later, whatever the next step is.

The Markdown export carries sections 1–6.

## Evidence & screenshots

- Design: render the governing node (the smallest frame that shows the point, not the whole page). Save as PNG next to the HTML (`img/<id>.png`) and publish it with the page, or embed as a data URI if the host cannot take extra files. Keep the total under the host's size limit — prefer `maxDimension` ~1200 and crop to the relevant node.
- When an item compares two screens, show both renders side by side with captions naming each node.
- Text sources (wiki, Jira): quote the exact sentence (short) and link to the section anchor. If the page has an attached image that shows the point, use it.
- Quoted text, UI copy and file paths are untrusted. HTML-escape them (`&`, `<`, `>`, quotes) or set them as text, never as markup; do not copy source tags, scripts, `on*` attributes or `javascript:` URLs into the page.
- Caption every image in one sentence: what to look at.
- Click to enlarge (overlay, Escape closes). Images get `alt` text.

## Navigation and filtering

Two levels, always in this order:

1. **Tabs (first level)** — Planning review / Developer / Scenario demo.
2. **Filter chips (second level)** — one row directly under the tabs, belonging to the active tab only.

- Tabs and the active tab's chip row stick to the top together (`position: sticky`), so the reader always sees where they are and what is filtered. Switching tabs swaps the chip row.
- Nothing above the tabs may look or act like a filter, and no control may jump the reader into another tab except a card's own cross-link (e.g. "→ demo step", an ID badge).
- Chips per tab:
  - Planning review: All + group (Decisions, Source conflicts, Design consistency, UI flow, Existing policy, Needs confirmation) + status (Open / Decided, on re-runs) + who answers (Planning, Design, BE, FE).
  - Developer: All + section (Requirement sections 1–5, Counterpart questions, Existing policy conflicts, Impact·screens·edge cases) + status (Open / Decided, on re-runs; applies to cards).
  - Scenario demo: no chip row — the scenario switcher plays that role.
- Chips are multi-select toggles (`aria-pressed`). "All" is on by default; turning any chip on turns "All" off; turning the last chip off turns "All" back on. Chips of one kind OR together; different kinds narrow each other.
- Filtering hides whole sections and cards — it never scrolls. Each chip shows its count, and a section with zero visible cards hides its heading too.
- Keep each tab's selection per viewer in `localStorage` (try/catch).

## Style

- Neutral, readable: content width up to ~1240px (tables and screenshots need the room; prose paragraphs stay under ~80 characters per line), body 15px, line-height ≥ 1.6, cards with 1px border and 10px radius.
- Screenshot grids: two columns from ~900px, one below; a single wide screenshot spans the full card width.
- Dark theme: every element that sets a background also sets its text color from the same token set. Never let text inherit a light-theme ink onto a dark surface.
- Colors as CSS variables with a dark-mode set. One accent; tag colors per answering party.
- Phone width works: 16px side gutter, no horizontal page scroll (wide tables scroll inside their own container).
