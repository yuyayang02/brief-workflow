---
name: playbook-eval
description: Use when designing a controlled evaluation or analyzing matched runs to determine whether a prompt or skill change improves agent behavior or causes regressions on the same tasks and model.
---

# Eval

Scale the design to the change: skip full evals for mechanical fixes and use only the controls that can change the decision.

## Blinding

- No `eval`, `test`, `judge`, `experiment`, `rubric`, `score`, `compare`, `benchmark`, `candidate` or `arena` in names or prompts you introduce where a candidate can see them. Use ordinary project-shaped names. Do not rename real project files to conceal the setup.
- The prompt looks like an organic user request. State the goal, not the experiment. Do not tell a candidate other candidates exist or ask it to list the skills, principles or files it applied. Assess behavior from the artifact, not self-report.
- A judge sees the rubric and outputs by sanitized label only, never by model or variant name. Use one scale across both sets. For pairwise judging, swap A/B order across two passes, count order flips as ties and check whether winners are simply longer.

## Steps

1. **Frame and preregister.** Freeze the variants, tasks, grading checks, exclusion rule and promotion threshold before running. Pair each variant with an unmodified control on identical `(task, model)` cells. Add a negative control when an edit could over-trigger or bloat unrelated work. For multi-part edits, try a minimal subset or leave-one-out comparison. Define deterministic checks first. Write a three-to-six criterion rubric only for subjective dimensions. Withhold both from candidates.
2. **Isolate the variants.** Use provided outputs or an authorized project evaluation harness. Isolate each run's inputs while matching natural context, project skeleton and required files. Do not launch agents or use private conversations as a dataset. If independent runs are required but unavailable, return the design and identify the missing runs.
3. **Pilot before scaling up.** Run the baseline once to rule out ceiling or floor effects. Use the same prompt per cell. When variance could flip the decision, plan at least two independent trials per cell. Respect the specified sample count, report spread and call gaps inside noise inconclusive.
4. **Grade deterministically first.** Skip subjective judging when the checks decide the outcome. Otherwise use independent blinded ratings when supplied. If none are available, present labeled pairs for human judgment. Never describe your own unblinded reading as an independent verdict.
5. **Verify adherence and check for contamination.** Inspect authorized run records, not self-reports. Did treatment actually load the variant? Did the control see a sibling variant, history or another run? Report missing records. Include all assigned runs and dropouts before any slice restricted to compliant runs.
6. **Read every output yourself** end to end. Compare the evidence to the ratings. Investigate disagreements for ambiguous criteria, order effects or verbosity bias. For prose or judgment, include blinded baseline-vs-variant pairs the human can assess directly.

Base the recommendation on the preregistered threshold and observed spread. Withhold judgment when missing runs or contamination could reverse it.
