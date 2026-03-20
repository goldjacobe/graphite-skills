# Graphite Create Stack Reference

This reference is the working-tree-specific playbook behind `graphite-create-stack`.

For the shared discovery prompt, validation-isolation workflow, recovery rules,
temporary compatibility guidance, and final verification checklist, read
[`../graphite-stack-shared/REFERENCE.md`](../graphite-stack-shared/REFERENCE.md).

## Goal

Turn uncommitted working-tree changes into an ordered Graphite stack without changing the final top-branch tree.

The invariant is simple: after the stack is built, the newest branch must have the exact same tree as if the current working tree had been committed all at once on top of the starting `HEAD`. The only allowed change is how that work is grouped into commits and branches.

## Preflight

Capture the current state before changing anything:

```bash
current_branch=$(git branch --show-current)
base_head=$(git rev-parse HEAD)
git status --short
git diff --cached
gt branch info
gt log short --stack
```

Use that output to record:

- `current_branch`
- `base_head`

`graphite-create-stack` does not replace the current branch name or remap an
existing PR onto one of the new slices. The current branch stays as the stack
base, and each `gt create` makes a new child branch above it. That means the
current branch may be trunk or any other editable branch.

If any of the following are true, stop and ask the user instead of improvising:

- the worktree is clean
- a rebase is in progress
- the branch is frozen, merged, or otherwise not editable
- the stack plan is still ambiguous
- the user cares about preserving a staged versus unstaged split and has not approved flattening it during tree capture

## Capture The Target Tree

You need a saved tree hash representing "commit everything that is currently in the working tree on top of `HEAD`."

Use this sequence:

```bash
git add -A
target_tree=$(git write-tree)
git reset
```

This intentionally stages everything just long enough to compute the target tree, then unstages it while leaving the files in place.

If the user has meaningful partial staging they want preserved exactly, stop and confirm a different plan before using this sequence.

Persist `target_tree` and `base_head` somewhere you can reliably reuse later.
Do not assume you will remember them. If `HEAD` changes after this point,
recapture them before you continue.

## Build Each Slice With `gt create`

Create-stack is the simpler flow. Do not detach `HEAD`, and do not manually move
existing refs. Keep the current branch as the base and mint new child branches
above it.

Typical loop for one slice:

```bash
git add path/to/file-a path/to/file-b
git diff --cached
git stash push --keep-index -m "cursor-stack-slice-1"
stash_ref=$(git stash list -1 --format=%gd)

# run the agreed validation here while only slice 1 is visible

gt create "feature/slice-1" -m "commit message" --no-interactive
git stash pop "$stash_ref"
```

Notes:

- `git stash --keep-index` is what makes validation honest. Without it, later
  slices can make the current slice look greener than it really is.
- Run validation before `gt create`, while only the current slice is visible.
- `gt create` should leave you on the new top branch. After `git stash pop`,
  the remaining slices are back in the working tree on top of that new branch.
- If a slice fails validation and only needs a small boundary tweak, restore the
  stash, restage the revised slice, and retry.
- If `HEAD` moved after preflight, stop and recapture `target_tree` and
  `base_head` before you create more branches.

From here, follow [`../graphite-stack-shared/REFERENCE.md`](../graphite-stack-shared/REFERENCE.md)
for the shared slice-isolation rules, recovery guidance, compatibility rules,
and final verification checklist.

## Worked Example: Build Three Child Branches

Current branch: `feature/code-tour-base`

Approved slice plan, oldest to newest:

1. `feature/code-tour-plumbing`
2. `feature/code-tour-backend`
3. `feature/code-tour-ui`

The working tree already contains all three slices, but nothing has been
committed yet.

Workflow:

```bash
base_head=$(git rev-parse HEAD)
git add -A
target_tree=$(git write-tree)
git reset

# build slice 1
git add shared/contracts.ts shared/contracts.test.ts
git diff --cached
git stash push --keep-index -m "cursor-stack-slice-1"
stash_ref=$(git stash list -1 --format=%gd)
# run slice 1 validation
gt create "feature/code-tour-plumbing" -m "add code tour plumbing" --no-interactive
git stash pop "$stash_ref"

# build slice 2
git add server/code_tour.ts server/code_tour.test.ts
git diff --cached
git stash push --keep-index -m "cursor-stack-slice-2"
stash_ref=$(git stash list -1 --format=%gd)
# run slice 2 validation
gt create "feature/code-tour-backend" -m "implement code tour backend" --no-interactive
git stash pop "$stash_ref"

# build slice 3
git add ui/code_tour.tsx ui/code_tour.test.tsx
git diff --cached
# run slice 3 validation
gt create "feature/code-tour-ui" -m "render code tour ui" --no-interactive
```

Then verify that `git rev-parse "feature/code-tour-ui^{tree}"` matches the
saved `target_tree`.

The original `feature/code-tour-base` branch still exists below the new child
branches. Create-stack does not ask which new slice should keep that name.

## Worked Example: Adjust A Slice After Failed Validation

Suppose slice 1 currently stages:

- `libs/private/redis-client/src/commands/ai/pr_generated_code_tour.ts`
- `libs/private/async-job-client/src/jobs/ai/pr_generation.ts`
- `libs/public/urls/src/queries/routes-by-topic/ai_routes.ts`

You stash the later slices, run validation, and discover that
`pr_generation.ts` only works if a later endpoint file moves with it.

Correct response:

1. Restore the hidden later slices with `git stash pop`.
2. Move `pr_generation.ts` out of slice 1 and into the later backend slice.
3. Restage the smaller slice 1.
4. Rerun validation with `git stash --keep-index`.
5. Continue only once the revised slice validates on its own.

Do not switch to split-style branch-name or PR-continuity logic here. The fix is
to reshape the slice, not to replace the current branch.
