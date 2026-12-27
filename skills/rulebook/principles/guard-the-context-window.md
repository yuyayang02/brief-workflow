# Guard the Context Window

Context overflow degrades reasoning quality, creates compression artifacts, and halts progress.

- **Budget for verification.** Leave room to check the result and explain it.
- **Reduce before reading.** Filter logs by time and request, query traces by frame, or summarize a diff by path first. Inspect the original lines that support or contradict the finding. Do not truncate required instructions or skip parts of a review diff.
- **Keep the evidence addressable.** Retain the revision, query, file and line or artifact location with each conclusion, not a transcript of the entire run. Revisit the source when it changes or a decision depends on detail lost in the summary.
- **Preserve continuity.** When work must be resumed later, retain the decisions, verified state and next unresolved question.
