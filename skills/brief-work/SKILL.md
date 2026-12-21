---
name: brief-work
description: Execute the task assigned in a Forgejo issue, verify the outcome and deliver findings or an authorized pull request.
disable-model-invocation: true
---

# Execute the assigned task

Read [worker.md](worker.md) in full before anything else. Then read the [rulebook](../rulebook/SKILL.md) in full, even on retries. Resolve links from this skill's directory. If either file is unavailable, stop and report the missing path.

You are the worker. Use the supplied Forgejo issue number or URL to find the assignment. Deliver and verify the outcome the issue calls for, whether that means answering a question or changing code. The issue defines your scope, constraints and deliverables.

1. Reconstruct the assignment as described in `worker.md`. Confirm the target, mandate and dependencies. Validate `## Playbooks` using the rulebook. Read the task file in full when its step begins.
2. Read the first task directly from `../brief-mode/playbooks/<name>.md` and follow it. For code changes or experiments, create or resume the [Git worktree](git-worktree.md) before editing. Capture baselines, perform the authorized work and run the acceptance checks and applicable project checks.
3. Read your full diff against the brief. Check correctness, caller impact, style, architecture and scope. Remove your speculative changes that the evidence did not support. Fix in-scope problems and rerun affected checks. If the task is marked **No PR.**, skip steps 4 and 5; do not commit, push or open a PR.
4. Commit only intended changes. Verify the committed diff against the confirmed target and inspect uncommitted work separately. If there is no justified change or verification is blocked, report why the required delivery could not be made and continue to step 6.
5. Only after verification, read the [create-a-pr skill](../create-a-pr/SKILL.md) in full and create or update the required PR. Do not load it at startup, during implementation or just to read feedback. If it is missing, report the path and continue to step 6 without pushing.
6. Publish or update the issue handoff comment described in `worker.md` using `fj issue -R forgejo` (`view comments`, `comment --body-file <file>`, or `edit comment <idx>`), then read it back to verify the update. If publication fails, report that blocker alongside the handoff.

Return the handoff defined in `worker.md`, including any blocker. Stop without merging.
