---
name: playbook-bug-fix
description: Reproduce a defect, isolate the first wrong decision and verify the fix against the original failure.
disable-model-invocation: true
---

# Bug fix

Be scientific. Every shipped line traces to runtime evidence. Belt-and-suspenders that "might help" is a hypothesis, not a fix. It does not ship. When evidence refutes a hypothesis, remove the edits it motivated. The smallest change the evidence justifies ships, nothing more.

1. Reproduce it yourself on the matching surface. Capture the revision, setup, exact input, expected result and actual failure. If it won't reproduce directly, synthesize the trigger, tighten conditions or instrument until it fires. Ask for a missing input only after driving the available surface as far as it goes. Never treat failure to reproduce as a fix.
2. Trace the affected subsystem and regression history. Form competing hypotheses and choose the observation that rules out the most alternatives. When program state is unclear, instrument it and read the actual state as the code runs.
3. Confirm the surviving mechanism before planning a fix. Find the first wrong decision. Is the state legitimate, or would a guard here hide the producer's bug? For a change across functions, sketch ownership, signatures and affected callers first. Check for the same fault elsewhere within scope.
4. When the bug has a cheap local test path, write the smallest regression test that would have caught it. Run it before the fix. If it passes or fails for the wrong reason, correct the test or reproduction first. For an expensive integration failure, keep a repeatable failing scenario instead.
5. Make the fix. Remove temporary probes. Verify on the same surface: the original repro now passes. Unit tests show branch behavior, not bug absence. Check nearby valid cases and affected callers. Inconclusive evidence or the wrong surface is not a pass.

Keep the failing and passing evidence for the same input, with sensitive values removed.
