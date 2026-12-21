# Git worktrees

Use Git only. Keep the primary checkout on its current branch and leave its index and files untouched. Use one authorized worktree per brief that requires code changes.

- Inspect the `forgejo` remote, target ref, branch ownership and `git worktree list --porcelain`. Name new branches according to the repository's conventions. When resuming, identify the branch from the linked PR or verified local work and reuse the matching worktree. Inspect status, log and uncommitted changes; never reset, discard or reuse unrelated work.
- During execution, fetch the target from `forgejo`. Start new work at that remote target, not the primary checkout's `HEAD`. Always use `../<project-name>-worktrees/issue-<issue>/` as the worktree path, where `<project-name>` is the primary checkout's directory name and `<issue>` is the brief's issue number. Reuse this path when resuming. Never force creation over an existing path or branch.
- For a new branch only: `git worktree add --no-track -b <branch> <path> forgejo/<target>`. For an existing local branch without a checkout: `git worktree add <path> <branch>`. If only a remote branch exists, verify ownership and resume its tip rather than starting over.
- Run edits and checks from the designated worktree. Review the complete committed change with `git diff <target-sha>...<head-sha>` and inspect `git status` separately. Confirm the current remote target before publishing. Stop on divergence, ownership uncertainty or missing history.
- No local merges, target-branch writes, forced pushes or automatic worktree cleanup.
