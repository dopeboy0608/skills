# Scenario demo (tab 3)

A clickable walk-through of the new feature so the meeting can **see** the flow, not read about it.
It is a discussion aid, not a prototype of the final code.

## Scope

- 1–3 main happy-path scenarios (pick the flows the spec spends the most on).
- The alerts/toasts/modals tied to decision items, reachable from the scenario (e.g. a "try with an invalid row" toggle).
- Mock data only, a handful of rows that make every state visible (one row per relevant status).
- No real API calls, no external scripts beyond the host's allowed CDNs.
- Mock rows and UI copy taken from sources are escaped or set as text (`textContent`), never inserted as HTML.

## Fidelity

| Mode | How |
|---|---|
| Full | Use the design's tokens (colors, type scale, spacing, radius) as CSS variables. Copy structure from the design context (columns in order, button placement, modal layout). UI copy verbatim. |
| Approximate | Rebuild from screenshots: match layout, column order, copy, and primary colors by eye. Show a small banner at the top: "Approximate rebuild from screenshots". |

Never invent behavior the sources don't define. Where behavior is undecided, show the step in an **"Undecided — D3"** state (dashed outline + badge) instead of picking an answer.

## Width and theme

- The demo tab uses the full page width (up to ~1600px). Put the step guide above the stage as a compact strip or a collapsible panel — never in a side column that squeezes the reproduced screen.
- The reproduced product screen keeps the product's own theme. If the product is light-only, force it inside the stage (`color-scheme: light` and explicit text colors on every surface) so a dark page theme cannot leave dark text on a dark ground or light inputs on light text.
- Everything outside the stage (guide, scenario switcher) follows the page theme with explicit colors.
- Wide grids scroll inside their own container; the stage itself never scrolls the page sideways.

## Structure

- Scenario switcher at the top (tabs or segmented control), plus a step indicator ("Step 2 of 5").
- A short caption under the stage for each step: what the user does, what should happen — one sentence per line.
- **Numbered badges** on the elements tied to review items (`D2`, `C1`, `P3`). Clicking a badge jumps to that card in its tab; each card links back with "→ demo step N".
- Reset button returns to the scenario start.
- Keyboard: buttons are real `<button>`s, overlays close with Escape.

## Grid-heavy screens

Render tables with a plain `<table>` inside a horizontally scrolling container. Keep the design's column order and header copy. Show only the columns that matter for the scenario if there are more than ~12, and say which were omitted in the caption.
