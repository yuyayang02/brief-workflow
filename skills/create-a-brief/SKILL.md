---
name: create-a-brief
description: Turn an agreed outcome into a self-contained brief and publish it as a Forgejo issue.
disable-model-invocation: true
---

# Create a brief

One independently verifiable outcome per issue. Every brief stands alone. A fresh worker needs only the issue and repository, not the original conversation.

State the intent and the check for done. The playbook supplies the steps. Include an implementation choice only when it is a real constraint. Give the symptom and reproduction, not a guess at the cause disguised as an assignment. Do not implement the task or run its checks.

Name the outcome in the title. Use the following `##` headings in order.

Open `## Goal` with what the user wants and why it matters.

In `## Assignment`, name the base branch (`Target:`), prerequisites (`Blocked by:`, or `none`) and scope (`Scope:`). Give the exact slice or comparison arm and the artifact or findings to return. Point to repository-relative files, symbols and reproductions. Link evidence rather than pasting context. Keep private conversations, local paths and worker startup instructions out of the issue.

In `## Playbooks`, list only the selected task's bare name without `.md`. If invoked without a selection, follow [the playbook selection rules](../brief-mode/SKILL.md#playbooks).

In `## Mandate`, state what may change, what must stay true and when to stop for a decision.

In `## Acceptance criteria`, give each observable outcome a checkbox. Each must be able to pass or fail. A duration or a list of completed steps is not an outcome.

In `## Verification`, pair each criterion with a setup, action, expected result and proof to keep. Ask for the real command output, the stored value, a recording of the flow or a before-and-after measurement.

When verifying or measuring commits, name each exact full SHA and its role. For measurements, specify the workload, metric, unit, sample count, what one sample represents and run order. Require the worker to report the actual SHAs and method alongside the results.

In `## Report`, ask for findings, checks, results and remaining risks, not delivery steps.

Creating a brief means creating its Forgejo issue. Resolve open scope decisions before publishing, follow the [Forgejo rules](../rulebook/SKILL.md#forgejo) and check for duplicates across all states. Create issues in dependency order with `fj issue -R forgejo create`. If #42 needs #41, use `fj issue -R forgejo depend add 42 41`. Verify the issues and dependencies and return their links, identifying which briefs are ready. Do not end after printing the brief text unless the user explicitly asked for a draft. If publication is blocked, report the blocker and return the draft text when useful. Do not start execution.
