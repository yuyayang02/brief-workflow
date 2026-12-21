---
name: brief-work
description: Execute the task assigned in a Forgejo issue, verify the outcome and deliver findings or an authorized pull request.
disable-model-invocation: true
---

# Execute the assigned task

Read [worker.md](worker.md) in full before anything else. Then read the [rulebook](../rulebook/SKILL.md) in full, even on retries. Resolve links from this skill's directory. If either file is unavailable, stop and report the missing path.

You are the worker. Use the supplied Forgejo issue number or URL to find the assignment. Deliver and verify the outcome the issue calls for, whether that means answering a question or changing code. The issue defines your scope, constraints and deliverables.

1. Reconstruct the assignment as described in `worker.md`. Confirm the target, mandate and dependencies. Validate `## Playbooks` using the rulebook. Follow the list in order, reading each file in full only when its step begins.
2. Read the first task directly from `../brief-mode/playbooks/<name>.md` and follow it. For code changes or experiments, create or resume the [Git worktree](git-worktree.md) before editing. Capture baselines, perform the authorized work and run the acceptance checks and applicable project checks.
3. Read your full diff against the brief. Check correctness, caller impact, style, architecture and scope. Remove your speculative changes that the evidence did not support. Fix in-scope problems and rerun affected checks. If the list ends here, return the agreed results and stop. Do not push or open a PR.
4. If the next step is `create-a-pr`, commit only intended changes. Verify the committed diff against the confirmed target and inspect uncommitted work separately. If there is no justified change or verification is blocked, report why the required delivery could not be made and stop.
5. Only after verification, read the [create-a-pr delivery playbook](../brief-mode/playbooks/create-a-pr.md) in full and create or update the required PR. Do not load it at startup, during implementation or just to read feedback. If it is missing, stop before pushing and report the path.

Return the handoff defined in `worker.md`, including any blocker. Stop without merging.
