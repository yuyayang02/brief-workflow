---
name: brief-work
description: Carry out the work the user has assigned and verify the result.
disable-model-invocation: true
---

# Execute the assignment

Work only on the task the user has assigned in context. If no task is specified, say so and stop. Do not look for work or invent a task.

Read the [rulebook](../rulebook/SKILL.md). The assignment defines the outcome and scope. Apply any accompanying skills as guidance for how to do the work. Resolve routine choices yourself and respect constraints and prerequisites.

Use the materials and methods appropriate to the task. Check the actual result against the assignment. Return the requested work or findings, with supporting evidence and relevant limitations. If blocked, preserve progress and name the smallest missing decision or resource.

## When working in a Git repository

For edits or experiments in the repository, use [git-worktree](../git-worktree/SKILL.md) to isolate the work. Reuse verified work on retries. Check the full change, including uncommitted files, and run applicable project checks. Identify the branch and worktree so the user can resume.

Leave changes uncommitted by default. When a commit or PR is requested and project rules permit it, commit only verified, in-scope changes. For a requested GitHub PR, verify the committed diff and use [create-a-pr](../create-a-pr/SKILL.md).
