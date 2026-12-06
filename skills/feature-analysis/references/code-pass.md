# Code pass

## Base ref

```bash
git remote                                     # the remote that points to the project (usually origin)
git fetch <remote>                             # refresh remote refs only
for b in prod main master; do git rev-parse -q --verify "refs/remotes/<remote>/$b" >/dev/null && { echo "$b"; break; }; done   # default = first that exists, in this order
git for-each-ref --sort=-committerdate --count=5 --format='%(refname:short) %(committerdate:relative)' refs/remotes/<remote>   # ignore the <remote>/HEAD entry
```

If none of `prod`, `main`, `master` exists, use the branch that `git symbolic-ref --short refs/remotes/<remote>/HEAD` names, or ask in the Phase 1 round when that fails too.

If fetch fails (no network, no permission), use the local remote refs and say so in the artifact header.

## Read without checkout

```bash
git grep -n -I -e '<keyword>' <ref> -- '<path glob>'
git show <ref>:<path>
git ls-tree -r --name-only <ref> -- <dir>
git log --oneline -n 20 <ref> -- <path>
```

Never `git checkout`, `git switch`, `git stash`, or write to the working tree.
With no git (an attached folder), read the folder as it is and write "code as attached, branch unknown" in the header.

## Scope control

1. Sweep with 3–6 keywords from the sources: screen names, column labels, API names, status names, message copy (UI copy is the best anchor — grep it verbatim).
2. If the sweep hits more than ~40 files across unrelated areas and no starting point was given, ask the user for a starting file or screen path (one of the two allowed mid-run questions). Otherwise narrow on your own.
3. Use parallel sub-agents for independent areas (e.g. list screen, modal, save path) when the host supports them.

## What to look for

| Look for | Why |
|---|---|
| Validations on the same action (order, messages) | New rules may conflict with or be shadowed by existing ones |
| Status / permission guards (disabled conditions, early returns, save filters) | Can block the new flow silently |
| Shared components and helpers the feature passes through | A change ripples to other screens |
| Enums, codes, type definitions | The spec's terms may not match code values |
| API request/response types | Missing fields → the design cannot be built without BE changes |
| Existing copy for the same situation | Two different messages for the same case |

Every finding cites `path:line` at the base ref.

## Existing policy conflicts

Write each as: **existing rule** (path:line, what it does) → **new flow step** it meets → **what happens** (blocked / silently changed / duplicated message) → **question** to settle.
Only report a conflict you traced in code. Suspicions go to "needs confirmation".

## Screens to check

Find router definitions (file-based routes, route tables) and menu/sidebar/navigation configs. Build:

| App | Menu name | URL path | Evidence |
|---|---|---|---|

If not found: one row, "not found in code", and which places you searched.

## Other repo

Same ref rules, with the base ref given in Phase 1. Cross-check each endpoint the feature needs: exists / missing / field mismatch (name, type, nullability, enum values).
If no other repo was given, write "counterpart repo not checked" in the developer tab — but still turn every API/server dependency you found into a counterpart-team card (`X`, see artifact-layout.md Tab 2 §6): missing fields, server re-validation the screen relies on, temporary mocks.
