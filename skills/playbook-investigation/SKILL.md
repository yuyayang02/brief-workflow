---
name: playbook-investigation
description: Use when investigating a specific question about existing code, configuration or history, such as explaining observed behavior, tracing a past decision or determining the impact of a proposed change.
---

# Investigation

Investigate read-only. Produce a cited explanation or recommendation, not a code change.

1. State the question, the decision it informs and what would disprove the leading explanation. Trace the entry point, callers, data and state transitions through to the observable result. Check the actual configuration and revision, not just the default path.
2. For motivation, answer from the record, not the code. Read relevant history and available design discussions. Cite what the authors wrote, mark your own inferences as inferences, and say what the record does not answer.
3. Check counterexamples and distinguish what the evidence proves from what it merely allows. If a live experiment or code change is needed, specify the smallest one and the result that would settle the question. Do not start it here.

Lead with the answer and cite the deciding evidence. For a decision, weigh the alternatives against doing nothing. State what remains uncertain.
