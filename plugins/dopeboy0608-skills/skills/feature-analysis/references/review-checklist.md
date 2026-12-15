# Review checklist

Run through this after reading the sources and the design, before writing items.
Each "no answer in the sources" becomes an item (`D`, `F` or `N`). Skip lines that do not apply to the feature.

## New states

- Every new status: its exact values, who sets it, and how an intermediate state looks (e.g. "scheduled but not sent yet"). Check that every screen draws that state the same way.
- Which cells, buttons and filters each state unlocks or locks — for every value, not just the happy one.
- What happens to a state after the reverse action (cancel, recall, revert): can the item go through the flow again, and does any validation still treat it as "already done"?

## New actions vs existing ones

- Existing buttons and row actions on rows in the new state (cancel, edit, duplicate, delete, bulk apply). Is each still allowed, blocked, or changed?
- Two actions with similar names (an existing "Cancel" and a new "Cancel on external service"): what each one undoes, and whether the old one now also undoes the new thing.
- Existing bulk actions that a redesign removes (a button replaced by an inline cell): is the bulk path still needed?
- Limits the existing action enforces (max rows, "already in progress" guard, permission) — reuse or define new ones.

## Editing and saving

- When an inline change is committed: immediately (own API call) or with the screen's Save. Mixed models on one grid need an explicit rule.
- Unsaved edits on the grid when the user opens a modal or runs an action that reloads data — block, warn or discard.
- Cells that become editable for rows that never had the feature turned on (an empty value field that opens on "not sent" rows).
- A changed value that invalidates a dependent one (a time moved so a schedule is now in the past; an amount lowered below a cap). What message, and what Cancel restores.
- Defaults: where each default comes from, and whether a later change to the source value carries over.

## Validation

- The full list of "cannot do this" reasons, their priority order, and their exact copy. Compare with the spec's conditions — list missing and extra ones.
- Where each check runs (on cell change, on submit, on the server) and whether a paste or bulk apply can bypass the cell-level check.
- Partial selections: some rows valid, some not — process the valid ones, or stop everything.

## Grouped records

- Linked / grouped / parent-child records: does an action on one apply to the group, and what if the group is only partly loaded on screen?

## Copy

- Same situation, different messages between the new screens and existing ones (titles of "not allowed" alerts, unit messages, toasts).
- Leftover labels from earlier designs (section names, old column names, sample rows that contradict the rules).
