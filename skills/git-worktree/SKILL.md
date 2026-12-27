---
name: git-worktree
description: Create or resume an isolated Git worktree for a task without disturbing the primary checkout.
disable-model-invocation: true
---

# Isolate work with Git

Identify the primary checkout, intended base and task branch. Inspect `git worktree list --porcelain`, branch history and ownership. Keep the primary checkout on its current branch and leave its index and files untouched.

Start a new branch at the requested ref or, for local work without a specified base, the current commit. For a remote base, verify the remote and fetch the intended branch before using its tip. Stop if the base, history or ownership is uncertain.

Follow repository naming and workspace rules. Use the requested or established path. Otherwise, where permitted, use `../<project-name>-worktrees/<task>/` relative to the primary checkout, with `issue-<number>` for an issue or a short task slug for local work. Never overwrite an existing directory or branch.

- Resume the matching checkout after inspecting its status, history and uncommitted changes. Preserve existing work.
- For an existing local branch without a checkout, use `git worktree add <path> <branch>`. For a remote-only task branch, verify ownership and resume its tip rather than starting over.
- For a new branch, use `git worktree add --no-track -b <branch> <path> <base>`.

Verify the checkout, branch and starting revision. Use this checkout for any authorized edits and checks. Return the location and branch privately. Worktree setup does not authorize implementation, resets, merges, pushes or automatic cleanup.
