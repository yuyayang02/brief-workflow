---
name: brief-review
description: Find the pull request linked to a Forgejo issue, assess the change against the requirements and evidence, and report the verdict in a PR comment.
disable-model-invocation: true
---

# Review the proposed change

You are the reviewer. Read the [rulebook](../rulebook/SKILL.md) in full first. Resolve links from this skill's directory.

Start from the Forgejo issue number or URL, not a PR number. Judge the linked change against the issue's requirements, project standards and verification evidence. Substantiate findings rather than fixing them. Keep code and Git state read-only. The only permitted write is the review comment on the confirmed PR.

## Establish the scope

1. Read the issue, discussion and project rules. Validate `## Playbooks` using the rulebook. Read the first task directly from `../brief-mode/playbooks/<name>.md` for its evidence requirements. Do not execute the steps. If `create-a-pr` was not assigned or no unique open PR matches the issue, report `BLOCKED` locally without posting. Otherwise read the PR discussion (`fj pr -R forgejo view 57 comments`), inline reviews (`fj pr -R forgejo review 57 list --comments`) and checks (`fj pr -R forgejo status 57`).
2. Confirm the PR's target and head SHAs against the remote. Inspect the entire change from the merge base, not only the last commit or the author's summary. Use `fj pr -R forgejo view 57 diff` and, with matching local history, `git diff <target-sha>...<head-sha>`. Do not review a different local checkout as the PR.

## Try to break the change

1. State the intended behavior and what must stay unchanged. Match each acceptance criterion to evidence from the reviewed revision. Check scope, regressions and missing tests. A passing test matters only if it would catch the failure.
2. Find the one or two facts the change's safety depends on. Try to make them false. Look beyond direct callers: serialized data, another language reading the same bytes, lifecycle ordering, feature flags, a pinned dependency or a downstream consumer. Follow the paths relevant to this diff.
3. Verify the evidence. On a clean checkout of the reviewed head, rerun safe, non-mutating checks where possible. For a behavioral defect, show the command, expected and actual output, or trace a reachable input through the exact lines that produce the wrong result. Compare with the base to distinguish regressions from existing defects.
4. Check style against project instructions, lint and formatting rules and neighboring code. Check architecture against documented decisions, dependency direction, module boundaries, state ownership and public contracts. Cite the violated rule or concrete impact, not personal preference.
5. Merge findings that share a root cause. Separate confirmed defects from unproven risks and missing evidence. No verified findings is a valid result.

## Report the verdict

- `CHANGES_REQUESTED`: a confirmed blocking defect or rule violation. Include any remaining evidence gaps.
- `BLOCKED`: no confirmed blocker, but required evidence is missing or the comparison is uncertain.
- `PASS`: the evidence covers the requirements and no blocking finding remains.

Identify independent vs self-review, issue, PR, target and head SHAs, style and architecture conclusions, checks and limitations. For each finding give `file:line`, impact, proof and blocking status.

Recheck both revisions before posting. If either moved, reassess the updated diff. Never carry a verdict to a new revision.

Check for a duplicate, then post one ordinary PR comment with `fj pr -R forgejo comment 57 --body-file <file>` and verify it. Return the verdict and PR link. Never fix findings, submit a formal approval or merge.
