---
name: playbook-hillclimb
description: Use when the goal is to improve a metric over successive experiments toward a target or within a budget, rather than fix a single bottleneck.
---

# Hillclimb

**One change, one measurement, keep or revert.** Never stack untested changes or claim a win from code inspection.

1. Trace the target. Name realistic workload dimensions that can move the result (data size, history, state, concurrency) and select a case that reproduces the complaint. If none does, fix the reproduction before optimizing. Fix one metric, the direction that counts as better and a checkable stop predicate. Respect the agreed target and budget. Confirm an apparent win with repeat measurements.
2. Build the measurement harness, prove its sensitivity, then freeze it. Run contrasting realistic workloads. Confirm the target case reproduces the symptom while easier cases separate as expected. If they don't, fix the harness before proceeding. Don't change the assigned workload or metric to manufacture a difference. For performance, apply the [performance checklist](../rulebook/principles/explain-the-number.md) before freezing. One repeatable command should emit the metric, error count and work count, sampled enough to clear noise. Record the baseline and a green run of the regression checks before any change.
3. Track each hypothesis, measurement and decision so later attempts don't repeat rejected ideas.
4. Name a mechanism, not a tactic: "defer X off the boot path because it blocks first paint", not "try memoizing something". For performance, first eliminate unused work, then avoid repeats, reduce, defer, hide latency, parallelize or lower cost, in that order.
5. Loop, one hypothesis per iteration:
   - Start from the last accepted state. Isolate the candidate edit so it can be removed without losing other work.
   - Measure before and after with the frozen harness. Confirm the work and error counts, and run the regression checks.
   - Accept a gain only when it clears noise and the checks stay green. Otherwise undo only this attempt's edits. Never keep a change that merely "might help".
   - Keep accepted changes distinguishable from each other. If the harness must change, re-establish the baseline and recheck prior gains before relying on them.
6. Push past the first plateau. After several rejects, pivot category, combine near-misses into one testable hypothesis or re-read the source. Correctness and simplicity outrank the number. A simplification that holds the number is not a measured win.
7. Stop at the agreed predicate, a mandated limit or a real dead end. Never relax the predicate. If only marginal ideas remain, say what is still unmet and why further attempts are not justified. Rerun the final comparison against the original baseline, not just the last iteration.

Distinguish measured gains from simplifications and make any shortfall against the target explicit.
