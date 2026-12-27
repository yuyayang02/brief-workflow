---
name: playbook-perf-issue
description: Diagnose and fix a specific performance problem using realistic workloads, traces and comparable measurements.
disable-model-invocation: true
---

# Perf issue

**You own the measurement story.** Tie every fix to a measurement. Don't read source instead of measuring.

1. Reproduce the user's workload on the matching surface. Capture a baseline trace and a separate uninstrumented measurement at the revision under test. Vet the baseline and each later number with the [performance checklist](../rulebook/principles/explain-the-number.md). Record workload, unit, sample definition, run order and noise before proposing a fix.
2. Trace the code to ground hypotheses. Don't claim a performance ceiling without running it first. Try these in order, cheapest first:
   1. Don't do it. Stop work whose result nothing uses rather than cheapening it.
   2. Do it, but don't do it again.
   3. Do it less.
   4. Do it later.
   5. Do it when they're not looking.
   6. Do it concurrently.
   7. Do it cheaper.

   When an earlier option meets the target, stop optimizing.
3. Plan the fix from the trace. If it crosses a function boundary, sketch ownership and callers first. Change one mechanism, review the diff and measure again before trying the next. Check that the same work completes correctly and that a delay did not just move to another user-visible step.
4. Capture a post-fix trace. Parse and compare the artifacts by phase, frame or operation. Explain the delta against the limiter. A gap inside run-to-run variation is no measurable difference. A comparison on the wrong surface is inconclusive, not a pass.

Keep exact revisions, method, spread and limiting factor alongside the measured change.
