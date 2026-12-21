# Hillclimb

For sustained, iterative improvement of one measurable thing against a target. A one-off fix is Bug fix or Perf issue.

**One change, one measurement, keep or revert.** Never stack untested changes or claim a win from code inspection.

1. Trace the target. Name realistic workload dimensions that can move the result (data size, history, state, concurrency) and select a case that reproduces the complaint. If none does, fix the reproduction before optimizing. Fix one metric, the direction that counts as better and a checkable stop predicate. Agree on a target and a minimum number of attempts so a lucky early win cannot end the run. Respect the brief's limits.
2. Build the measurement harness, prove its sensitivity, then freeze it. Run contrasting realistic workloads. Confirm the target case reproduces the symptom while easier cases separate as expected. If they don't, fix the harness before proceeding. Don't change the assigned workload or metric to manufacture a difference. For performance, apply the [performance checklist](../../rulebook/principles/explain-the-number.md) before freezing. One repeatable command should emit the metric, error count and work count, sampled enough to clear noise. Record the baseline and a green run of the regression checks before any change.
3. Keep a decision log in an approved local scratch location outside the deliverable. Use one `decision.tsv` row per attempt: id, hypothesis, change, before, after, delta, tests, verdict, note. Read it before each attempt.
4. Name a mechanism, not a tactic: "defer X off the boot path because it blocks first paint", not "try memoizing something". For performance, first eliminate unused work, then avoid repeats, reduce, defer, hide latency, parallelize or lower cost, in that order.
5. Loop, one hypothesis per iteration:
   - Start from the last accepted state. Isolate the candidate edit so it can be removed without losing other work.
   - Measure before and after with the frozen harness. Confirm the work and error counts, and run the regression checks.
   - Accept a gain only when it clears noise and the checks stay green. Otherwise undo only this attempt's edits. Never keep a change that merely "might help".
   - Record the row either way. Keep each accepted change separately identifiable for the final diff. If the harness must change, re-establish the baseline and recheck prior gains before relying on them.
6. Push past the first plateau. After several rejects, pivot category, combine near-misses into one testable hypothesis or re-read the source. Correctness and simplicity outrank the number. A simplification that holds the number is not a measured win.
7. Stop at the agreed predicate, a mandated limit or a real dead end. Never relax the predicate. If only marginal ideas remain, say what is still unmet and why further attempts are not justified. Rerun the final comparison against the original baseline, not just the last iteration.

**Report:** metric and target, baseline to final with percent delta, iterations kept vs discarded, one line per accepted change, the decision log location, final checks and best remaining idea.
