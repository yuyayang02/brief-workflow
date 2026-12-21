# Guard the Context Window

Context overflow degrades reasoning quality, creates compression artifacts, and halts progress.

- **Size phases and cap scope.** Limit files per phase, budget for the checks and reserve room for the handoff.
- **Reduce before reading.** Filter logs by time and request, query traces by frame, or summarize a diff by path first. Inspect the original lines that support or contradict the finding. Do not truncate required instructions or skip parts of a review diff.
- **Keep the evidence addressable.** Retain the revision, query, file and line or artifact location with each conclusion, not a transcript of the entire run. Revisit the source when it changes or a decision depends on detail lost in the summary.
- **Checkpoint at boundaries.** Record the decision, rejected alternatives, verified state and next unresolved question before moving on.
