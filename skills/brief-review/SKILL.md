---
name: brief-review
description: Assess the requested work against its goals and constraints, test key assumptions and check whether the evidence supports the conclusions.
disable-model-invocation: true
---

# Review the work

Read the [rulebook](../rulebook/SKILL.md). Review the result the user identified against the intended outcome and constraints. If the result or a necessary reference is missing, say what you need rather than guessing. Do not modify the work.

Identify the assumptions that matter most to the conclusion. Look for counterexamples and alternative explanations. Check whether the evidence supports the claims and covers the requirements. Use safe, non-mutating checks suited to the material.

Lead with confirmed findings in order of impact. Point to the relevant evidence and explain why each finding matters. Distinguish defects from plausible risks and missing evidence. If you find no defects, say so without overstating what you verified. Return the review in the conversation and distinguish self-review from independent review.

## When reviewing Git changes

Keep the index and refs untouched. Identify the revision or local scope reviewed.

- **Local edits:** inspect `git status --short`, staged and unstaged diffs, and relevant untracked files.
- **Commit:** inspect the named commit against its parent. For a merge, establish the intended parent before drawing conclusions.
- **Branch:** resolve base and head and inspect the entire `git diff <base>...<head>` from their merge base.
- **Issue or PR:** confirm the repository and resource type. For an issue, read its requirements and discussion and identify the linked change. For a PR, confirm the base and head revisions, then inspect the full diff, discussion, inline reviews and checks. Use local evidence only if revisions match.

For code changes, trace affected callers and contracts. Check tests, style and architecture against project rules and concrete impact. Distinguish regressions from baseline defects. Support behavioral findings with a reproduction or a reachable path through the code.

Only when explicitly asked to publish, confirm the PR and active account, recheck both revisions and reassess if either moved. Check for duplicates, omit private paths and sensitive output, then post and verify one ordinary comment. Never approve or merge.
