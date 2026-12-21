# Build the Lever

When the work isn't trivial, build the tool that does it (a codemod, script, generator, or rerunnable check) instead of doing it by hand. The bar is triviality, not repetition. Skip the tool only for a couple of obvious edits or when an existing tool already does the job.

- Do the first unit by hand, then build the tool and prove it by rerunning it on that unit. Make it safe to rerun.
- Prefer a deterministic transformation to repeating the same judgment across many files. Encode the selection rule, the exclusions and the verification in the tool.
- Leave the reviewer something to rerun. For read-only work give the exact query or command. Keep scratch tools out of the deliverable; include a durable tool only when it belongs in the brief.
- Build the smallest script that does or proves the job, never a framework.
