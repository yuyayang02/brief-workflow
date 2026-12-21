# Investigation

**No PR.** Investigation requests are read-only. They produce a cited explanation or a recommendation, not a code change.

1. State the question, the decision it informs and what would disprove the leading explanation. Trace the entry point, callers, data and state transitions through to the observable result. Check the actual configuration and revision, not just the default path.
2. For motivation, answer from the record, not the code. Read the commits and PR discussions that introduced the behavior and each later change. Cite what the authors wrote, mark your own inferences as inferences, and say what the record does not answer.
3. Check counterexamples and distinguish what the evidence proves from what it merely allows. If a live experiment or code change is needed, specify the smallest one and the result that would settle the question. Do not start it here.

**Report:** lead with the answer. For an explanation, cover key concepts, how it works, where things live and gotchas. For a decision, compare alternatives and tradeoffs, including doing nothing. Give your judgment and push back if the premise is wrong. Cite paths, symbols, revisions or links and state what remains uncertain.
