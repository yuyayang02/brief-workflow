---
name: create-a-pr
description: Open or update a GitHub pull request for a verified branch using the GitHub CLI.
disable-model-invocation: true
---

# Deliver a GitHub pull request

Confirm the target repository and base branch, the source repository and branch, and the active account with `gh auth status`. Check every push URL with `git remote get-url --push --all <remote>` against the intended source repository. Do not assume a remote name or that the source and target are the same repository.

Inspect `git diff <target-sha>...<head-sha>` and uncommitted work separately. Ensure verification covers the exact head and no intended changes are missing. Stop on stale evidence, missing history or uncertain ownership.

Check `gh pr list --repo <owner/repo> --state all --base <base> --head <branch>` on the target. Account for result limits and match the source repository, not just the branch name. Reuse a matching open PR. Stop on a failed lookup, ambiguous match, closed or merged PR, or unexpected remote changes.

Push only the verified head to the source branch if needed. Never force-push or write to the target branch. Confirm the remote SHA and recheck for an existing PR before creating one.

Use `gh pr create --repo <owner/repo> --base <base> --head <head>` or `gh pr edit` for an existing PR. For a fork, qualify the head as `<user>:<branch>`. Preserve human edits. Use `type(scope): 中文主题` and explain the impact and verification in Chinese. Include a closing reference only when intended. Keep private paths, credentials and conversation out.

Verify the PR with `gh pr view` and `gh pr diff`. Return its URL and actual check status. Do not approve or merge.
