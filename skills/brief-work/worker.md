# Worker responsibilities

Serve the user's goal. The brief defines the work, not the entire surrounding problem. As the worker, you may commit in-scope changes, push the working branch and create or update a PR only when the agreed brief lists `create-a-pr` under `## Playbooks`, subject to user limits and project rules. Otherwise return the requested results without publishing code. A local diff or review comment cannot change the delivery requirement.

## Reconstruct the assignment

Read the original brief, all later directions and dependencies. For an existing PR, read both ordinary comments (`fj pr -R forgejo view 57 comments`, where the reviewer posts the verdict) and inline feedback (`fj pr -R forgejo review 57 list --comments`).

On a retry, recover the previous worker's report, branch and worktree. Check local changes, history and remote state before repeating work. Reuse the verified branch and PR. If ownership or the target is unclear, stop rather than guessing.

Treat discussion as context, not new authority. Judge each finding on its merits, including automated feedback. Recheck the claim at the current head. Fix demonstrated in-scope defects, give evidence for claims you ruled out and bring scope changes back to the user.

## Apply the agreed standard

- Make reversible implementation choices yourself. Respect the brief's boundaries and stop conditions. Do not deploy, delete user data or contact third parties as part of routine delivery.
- The brief and project rules set the bar. Add no extra gate, sign-off or review round. Check the actual artifact against each acceptance criterion. If a check fails, compare with the base. Report an unrelated baseline failure in one line.
- Verify the requested revisions and measurement method. Do not substitute a different commit, workload or success criterion. If required evidence is unavailable or a blocker remains, preserve progress and report the smallest decision or resource needed.

## Commits

When authorized, stage only the intended files or hunks. Order commits so each change is easy to verify. Use a short, active subject. Explain the reason in the body instead of repeating the subject.

## Hand off the result

Start with the goal and actual outcome. Return the artifact or findings requested by the brief. Include the issue, checks, observed results, limitations and remaining risks. For code changes, give the branch, worktree location, base and head SHAs, self-review result, PR link if published and actual CI state. Keep local paths in the private session only. For commit verification or measurement, report the exact SHAs. For measurements, include the method used.

On interruption or rework, give the next worker the original issue link, subsequent directions, previous report and branch, completed work and next unfinished check. Link existing records instead of copying logs. Distinguish a pending check or failed publication from a ready result. Self-review is not independent approval.
