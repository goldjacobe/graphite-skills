# Graphite Stack Shared Reference

This reference contains the playbook shared by `graphite-split-stack` and
`graphite-create-stack`.

Read the skill-specific `reference.md` first for the correct starting state:

- `graphite-split-stack`: branch already contains the work to split
- `graphite-create-stack`: work is still uncommitted in the current working tree

Use this shared reference for the parts that are the same in both skills:
planning the slices, isolating one slice for validation, recovering from a bad
slice attempt, and verifying the finished stack.

This shared reference intentionally does not own branch-name continuity,
existing-PR continuity, descendant handling, or manual ref rewrites. Those
belong only to `graphite-split-stack`. It also does not own the
`gt create`-specific branch minting loop, which belongs to
`graphite-create-stack`.

## Shared Defaults

- Ask the user for the stack plan before changing anything.
- Prefer 2-4 slices unless the user already has a specific breakdown.
- Treat the stack as ordered oldest to newest.
- Validation is repo-specific. Ask what each slice must pass, or infer the
  smallest relevant lint, build, and test commands from the repo.
- Branch naming conventions are repo-specific. Confirm them instead of assuming
  a house style.
- Do not rely on repo-local helper scripts unless the user explicitly wants
  them.
- Use generic `git` and `gt` surfaces by default unless the skill-specific
  reference says otherwise.

## Discovery Prompt

Before touching refs or creating new branches, get the user to approve a
concrete slice plan.

Use a prompt shaped like this:

```text
I can turn this into a Graphite stack, but I want to confirm the plan first.

Proposed slices, oldest to newest:
1. <slice 1 summary>
2. <slice 2 summary>
3. <slice 3 summary>

For each slice, please confirm:
- branch name
- commit message or theme
- validation it must pass
- whether temporary placeholder code is acceptable if an early slice needs it to stay green
```

If the user has not already specified the slice plan, inspect the diff and
propose one before mutating anything.

If the task is `graphite-split-stack`, the split-specific docs add extra
questions about keeping the old branch name and whether the current PR should
close. Do not ask those questions for `graphite-create-stack`.

Good default heuristics:

- Put low-risk foundation work first.
- Put changes that unlock later changes below their dependents.
- Keep each slice independently buildable and testable.
- If a logically clean slice plan would leave an earlier slice red, first
  consider a
  small slice-boundary adjustment.
- Save broad cleanup, docs, and mechanical follow-ups for the end unless they
  are required earlier.

## Shared Preflight Notes

Agree on validation commands before branch surgery begins.

If Graphite says the current branch is untracked, track it before you start:

```bash
gt track -p <parent-branch>
```

Persist the skill-specific saved values you will need later, such as:

- the saved tree hash from preflight
- the saved base or original `HEAD` SHA
- the stash ref currently holding later slices

Do not rely on memory for these values. Keep them in shell variables, notes, or
captured command output you can refer back to later.

## Isolate And Validate One Slice At A Time

After the skill-specific reference has put you into the right starting state,
build each approved slice in order.

For each slice:

1. Stage only that slice with `git add -p`, `git add <pathspec>`, or both.
2. Verify the staged diff:

```bash
git diff --cached
```

3. Hide later-slice changes so validation sees only the current slice.
   Recommended:

```bash
git stash push --keep-index -m "cursor-stack-slice-<n>"
git stash list -1 --format=%gd
```

Record the stash ref you plan to restore later.

4. Run the agreed validation while only the current slice is visible.
5. If validation passes, use the skill-specific branch creation flow:
   - `graphite-create-stack`: use `gt create`
   - `graphite-split-stack`: follow the split-specific commit, branch, and
     `gt track` flow
6. Restore the hidden changes before you start the next slice:

```bash
git stash pop <stash-ref>
```

Hard stop if a slice cannot pass validation independently. The whole point of
the stack is that each branch stands on its own.

## If Validation Fails

When a slice fails validation, decide which of these cases you are in:

- the slice boundary needs a small tweak
- an approved temporary shim is needed
- the base moved and your saved preflight data is stale

If the fix is a small slice-boundary tweak that stays true to the approved plan,
you can adjust the slice without re-asking the user.

If you would need a new temporary shim or a materially different split, stop and
ask the user instead of improvising.

If you used `git stash --keep-index`, restore that stash before you reshape the
slice. Do not keep iterating on a partial worktree while the later slices are
still hidden.

If `git stash pop` overlaps because you already reset or edited the kept slice
paths, restore those temporary local edits back to the last known clean state
and then replay the stash. The goal is to get back to the full original dirty
tree before you restage the revised slice.

If `HEAD` changed after preflight, stop using the saved tree hash immediately
and rerun the skill-specific capture steps before you continue.

## Temporary Compatibility Code Is Allowed

Sometimes the clean logical slice plan is not the same as the smallest passing
stack shape.

It is acceptable for an intermediate slice to introduce temporary code such as:

- a compatibility adapter
- a temporary export or wrapper
- placeholder wiring
- a no-op implementation
- a fallback code path or feature flag

This is only acceptable when all of the following are true:

- the user approved that strategy
- the temporary code is the smallest thing that keeps the intermediate slice
  green
- a later slice removes that temporary code
- the final top branch tree still matches the saved tree from preflight

Do not treat temporary compatibility code as a free excuse to redesign the
feature mid-stack. It exists only to make the stack valid and reviewable.

## Complex Handling Patterns

These are common situations where the stack needs more than "just divide files
by folder."

### Producer Before Consumer

If one slice introduces a new API and a later slice switches callers to it, the
earlier slice may need a temporary adapter so the old callers still compile and
tests still pass.

Typical order:

1. introduce the new producer plus compatibility path
2. switch consumers
3. remove the compatibility path

### Shared Refactor Plus Behavior Change

If a feature mixes mechanical refactors with behavioral changes, put the shared
refactor first only if it is independently safe. Otherwise, include just enough
supporting code in the first slice to keep the later behavioral slice small and
green.

### File Moves And Renames

Large moves are often easier to review if they stay with the branch that still
compiles after the move. That may mean a move lands with a temporary re-export,
forwarding wrapper, or duplicate registration that a later slice removes.

### Branch Name Collisions

If a desired stack branch name already exists locally or remotely, stop and
confirm the alternative naming plan before moving on. A clean stack with the
wrong branch names can still break the intended review flow.

## Final Verification

Run these checks before calling the stack done:

```bash
git rev-parse "<top-branch>^{tree}"
git status --short
gt log short --stack
gt branch info
```

All of the following must be true:

- the top-branch tree hash exactly matches the saved tree hash from preflight
- `git status --short` is empty
- branch names match the approved slice plan
- each slice passed the agreed validation

If the tree hash differs, stop immediately. Use `git diff --stat "<saved-head>"
"<top-branch>"` only if the skill-specific reference gave you a meaningful base
commit to compare against.
