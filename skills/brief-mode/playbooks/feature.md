# Feature

**You own the design. Plan, review, verify.**

1. Trace the affected subsystem from entry point to observable result. Identify the current contract, who consumes it, what changes and what must not change.
2. Name the data shape before writing logic. When the change crosses a function boundary, sketch two different shapes for it (types, signatures, module boundaries). Pick the one where each piece of state has one owner, each task has one way to do it and callers need to know least.
3. Write a short sequencing checkpoint. Keep all four questions, using `n/a` with a reason when a dimension does not apply:
   - **Blocking first steps.** Which prerequisites and checks must pass before the rest can start?
   - **Independent workstreams.** Which files, services or layers can be proved separately? Which changes only make sense together?
   - **Shared mutable state.** Can independent facts have separate owners? Serialize writes only for real invariants.
   - **Smallest safe decomposition.** What is the smallest end-to-end slice? Why keep a coupled change together?
4. Implement one verifiable slice at a time in the assigned worktree. Revisit the checkpoint at phase boundaries. For upstream-derived files, check against the source. Apply a shared primitive change to all affected in-scope consumers and verify each. Surface any required changes outside the mandate.
5. Exercise the real surface with a concrete input. Check the main path, failures and existing behavior at risk. An inconclusive result or a test on a different surface is not a pass.
6. For a contested design, test the strongest objection against the alternatives. Return unresolved product choices to the user.

**Report:** what the user can now do, what you chose and why, the sequencing checkpoint, evidence for each slice and open decisions. Use a table when alternatives need comparison.
