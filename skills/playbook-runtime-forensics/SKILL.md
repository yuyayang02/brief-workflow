---
name: playbook-runtime-forensics
description: Diagnose a live process by capturing and testing runtime signals in an authorized reproduction environment.
disable-model-invocation: true
---

# Runtime forensics

Instrument the live process. Ground the diagnosis in observed signals rather than proposing a fix from source alone.

1. Identify the allowed process, revision, workload and trigger. Capture the live signal on the matching surface: a CPU profile for a spinning process, a heap snapshot for a leak, a browser trace for a visual glitch. Record when the symptom starts and stops.
2. Reduce the artifact to the deciding fact: the function on the hot path, the retainer chain from the leaked object to a GC root, the loop firing without input. Query large artifacts locally and keep the query and relevant samples, not an entire dump in the conversation.
3. Prove the mechanism before believing it. Predict what a probe should reveal. Compare the signal with and without the trigger in the authorized reproduction environment. Account for the cost of instrumentation. Never patch a shared or production process.
4. Map the finding back to source at the captured revision: file, symbol and the line that allocates, schedules or blocks. If you cannot observe the predicted difference, label the explanation a hypothesis. Remove only your temporary probes and confirm the capture has stopped.

Keep sensitive captures private. If the mechanism remains uncertain, identify the next observation that would settle it.
