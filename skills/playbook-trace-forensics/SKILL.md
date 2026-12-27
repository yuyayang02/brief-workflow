---
name: playbook-trace-forensics
description: Use when diagnosing stalls or resource use from an existing trace, CPU profile, heap snapshot or thread dump, or comparing captures to explain what changed between runs.
---

# Trace forensics

The capture already exists. Treat it as a fixed dataset. Read it, don't rerun it. Preserve the original artifact.

1. Identify the revision, capture window, format and units. Use DevTools or a trace parser for `.cpuprofile` and `.json.gz`, a text reader for a spindump, heap tooling for a heap snapshot. Check for missing samples, truncated intervals and absent symbols.
2. Transform the raw artifact into a form you can query before reading it in bulk. For example, load the trace into SQLite, one row per sample, frame or node. Preserve sample weights, timestamps and parent IDs.
3. Narrow to the cause. Query for the frames that hold the most time and walk the call tree to the hot path. Distinguish self time from inclusive time. For a leak, follow the retainer chain from the leaked object to a GC root. For a spindump, find the thread stuck on CPU or blocked and its wait reason.
4. Attribute to source. Map the hot frame to file, symbol and line via the artifact's own symbols. A frame with no source mapping is not yet a diagnosis. Resolve the symbols or say plainly what the artifact lacks.
5. If you have paired captures, confirm comparable workloads and diff the same paths and intervals. Say whether the predicted change appears. Otherwise mark the finding as the strongest hypothesis the artifact supports, not a confirmed cause.

Cite the query or samples behind the diagnosis. Do not implement a fix.
