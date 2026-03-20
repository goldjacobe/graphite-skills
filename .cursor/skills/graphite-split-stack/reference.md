# Graphite Split Stack Reference

This reference is the split-specific playbook behind `graphite-split-stack`.

For the shared discovery prompt, validation-isolation workflow, recovery rules,
temporary compatibility guidance, and final verification checklist, read
[`../graphite-stack-shared/REFERENCE.md`](../graphite-stack-shared/REFERENCE.md).

## Goal

Split one branch into an ordered Graphite stack without changing the final top-branch tree.

The invariant is simple: after the split, the newest branch must have the exact same tree as the original branch before the split. The only allowed change is how that work is grouped into commits and branches.

## Preflight

Capture the current state before changing anything:

```bash
original_branch=$(git branch --show-current)
original_head=$(git rev-parse HEAD)
original_tree=$(git rev-parse HEAD^{tree})
git status --short
gt info "$original_branch"
gt children
gt log short --stack
```

Use that output to record:

- `original_branch`
- `original_head`
- `original_tree`
- `original_parent`
  Read the `Parent:` line from `gt info "$original_branch"`.
- any tracked children

If any of the following are true, stop and ask the user instead of improvising:

- the worktree is dirty
- a rebase is in progress
- the branch is trunk
- the branch is frozen, merged, or otherwise not editable
- the split plan is still ambiguous

If `gt children` shows tracked descendants, prefer keeping the original branch name on the new top branch unless the user explicitly wants otherwise. That is the closest manual analogue to how the built-in `gt split` preserves descendants.

## Normalize To Working-Tree Changes

### 1. Normalize to one commit

If the branch has more than one commit, squash it first:

```bash
gt squash --no-edit
```

The goal is to get to one logical "all changes" commit quickly, then re-split it in a controlled order.

### 2. Turn the single commit back into working-tree changes

Detach first so you can rewrite branch refs without staying checked out on them:

```bash
git checkout --detach
git reset --mixed HEAD^
```

Now `HEAD` is detached, the branch changes are back in the working tree, and the original branch ref still exists so you can either reuse or delete that name later.

From here, use the shared reference to isolate and validate each slice, then use
the split-specific flow below to turn those validated slices back into named
branches.

## Rebuild The Split Branches

When the shared flow reaches "create this slice as a branch", split-stack uses
manual ref rewrites:

```bash
git commit -m "slice commit message"
git branch "<branch-name>" HEAD
git branch -f "<branch-name>" HEAD
```

Use `git branch -f` when the slice is the one that should keep the original
branch name or when you are intentionally overwriting an existing local ref.

Repeat that commit-and-ref step for each validated slice, oldest to newest.

## Handle The Original Branch Name

There are only two supported outcomes:

### Outcome A: one split branch keeps the original name

That branch preserves the PR attachment. The branch with the old name can be the
top branch or an earlier slice, but make that choice explicit with the user
before you move the ref.

### Outcome B: no split branch keeps the original name

Only do this when the user explicitly expects the original PR to be closed.

After all replacement branches exist, delete the stale local ref for the old
branch name:

```bash
git branch -D "$original_branch"
```

Do not silently choose this outcome.

## Rebuild The Graphite Parent Chain

After the slice refs exist, track them oldest to newest:

```bash
gt track "<branch-1>" --parent "$original_parent"
gt track "<branch-2>" --parent "<branch-1>"
gt track "<branch-3>" --parent "<branch-2>"
```

`gt track` can also repair stale metadata, which is why it is the right tool
after manually moving branch refs.

If `gt track` rejects a parent because it is not in the branch history, stop
and inspect the commit order. That usually means the split commits were created
in the wrong order or a branch ref was attached to the wrong commit.

## Switch To The Rebuilt Top Branch

After all refs are created and tracked, switch to the newest split branch:

```bash
git switch "<top-branch>"
```

That branch should represent the same full tree the original branch had before
the split.

## Child-Branch Caveat

The built-in Graphite CLI split flow preserves descendants by reparenting them
onto the new top branch and restacking them.

The manual workflow should be conservative here:

- Record existing children before the split.
- Prefer keeping the original branch name on the new top branch when children
  exist.
- After rebuilding the split stack, inspect the stack again with
  `gt log short --stack`.
- If descendants show `needs restack`, run `gt restack` and verify the result.
- If the original branch name moved to a non-top slice or disappeared entirely
  and descendants exist, call that out as higher risk and get explicit approval
  before you continue. Descendant recovery may require additional restacking
  work.

Do not hand-wave this away. Descendants are the main place where a manual split
differs from the built-in command.

## Worked Example: Keep The Original Name

Original branch: `feature/invite-workflow`

Approved split, oldest to newest:

1. `feature/invite-models`
2. `feature/invite-workflow`

Workflow:

```bash
gt squash --no-edit
git checkout --detach
git reset --mixed HEAD^

# build slice 1
git add server/invites/models.ts
git add server/invites/models.test.ts
git commit -m "extract invite domain models"
git branch "feature/invite-models" HEAD

# build slice 2
git add -A
git commit -m "implement invite workflow"
git branch -f "feature/invite-workflow" HEAD

gt track "feature/invite-models" --parent "<original-parent>"
gt track "feature/invite-workflow" --parent "feature/invite-models"
git switch "feature/invite-workflow"
```

Then verify that `git rev-parse "feature/invite-workflow^{tree}"` matches the saved `original_tree`.

## Worked Example: Close The Original PR

Original branch: `feature/search`

Approved split, oldest to newest:

1. `feature/search-backend`
2. `feature/search-ui`

The user explicitly confirmed that the original PR tied to `feature/search` should be closed.

Workflow:

```bash
gt squash --no-edit
git checkout --detach
git reset --mixed HEAD^

# build slice 1
git add backend/
git commit -m "add backend search index changes"
git branch "feature/search-backend" HEAD

# build slice 2
git add -A
git commit -m "add search UI workflow"
git branch "feature/search-ui" HEAD

git branch -D "feature/search"

gt track "feature/search-backend" --parent "<original-parent>"
gt track "feature/search-ui" --parent "feature/search-backend"
git switch "feature/search-ui"
```

The original branch name is gone by design, so the old PR should not be expected to remain attached.
