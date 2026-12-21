---
name: create-a-pr
description: Deliver a verified task branch as a pull request on Forgejo.
disable-model-invocation: true
---

# Create a PR

The required delivery step for a task not marked **No PR.**, after the worker has verified the commits.

Work from the task worktree against the brief's target. Keep unrelated work out. Check for prior delivery across all PR states before pushing. Reuse the matching open PR. Stop on a closed, merged or ambiguous match, an unexpected remote update or stale evidence.

Title: `type(scope): subject`, naming a real symbol when one carries the change. Body: a one-minute briefing under 40 lines with these `##` headings in order, dropping empty ones: `## Why`, `## What changed`, `## Scope`, `## Tradeoffs` (only rejected alternatives a reviewer would otherwise ask about), `## Blast Radius`, `## Verification`.

Open `## Why` with the user's goal and a closing issue reference such as `Closes #42` for the brief's issue. Give expected and observed results in `## Verification`. Link long logs and tables.

Push only the verified head to the task branch on `forgejo`. Skip the push if already current. Confirm the remote SHA and recheck for an existing PR. Update stale text without overwriting human edits, or open a new PR ready for review with `fj pr -R forgejo create`, never a `WIP:` title. Verify the open PR, closing issue reference, base, head, diff and CI state. Opening a PR does not start monitoring, review or merge.
