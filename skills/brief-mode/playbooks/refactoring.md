# Refactoring

**You own the contract. The structure changes. The behavior does not.** If cleanup reveals a missing feature or a real bug, report it separately.

1. Pin the behavior contract first. Trace the affected subsystem to learn the contract. Before any structure moves, capture current behavior with a characterization test, snapshot or equivalence harness. Type check and lint are not a pin.
2. Name the structure the code is missing. Boring code stays when the shape is already clear and local. The reshape must remove branches, invalid states or needless work for the reader, not add indirection.
3. Name the target shape. State what the module layout, types and call graph should be if built today. Across function boundaries, sketch signatures, ownership and caller impact before the move.
4. Subtract before you add. Within scope, remove dead paths, collapse forwarding wrappers, drop redundant validators and remove orphan references before introducing the new shape. Keep the smallest change that reaches the target.
5. Move in small behavior-preserving steps, each keeping the pin green. For internal API reshapes with no compatibility obligation, migrate every caller and delete the old API in the same wave. Spot-check every rename against the actual files. Renames silently miss usages in strings, prose and back-references. Stop before breaking an external contract.
6. Prove behavior is unchanged on the real artifact. Diff old and new outputs for the same inputs, replay a recorded baseline or run the actual user scenario. Investigate every unexplained difference.
7. Confirm the change is worth keeping. The success measure is reduced reader load. If the diff does not lower reader load somewhere, undo your speculative edits. Order the work as subtraction, reshape, then any follow-on cleanup.

**Report:** the structure that changed, the contract you pinned, the equivalence proof, the reader-load difference and what you kept or discarded. No new behavior.
