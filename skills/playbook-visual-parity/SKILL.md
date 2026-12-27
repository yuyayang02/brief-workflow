---
name: playbook-visual-parity
description: Verify pixel-exact parity during a visual migration with a stable baseline and reproducible image diffs.
disable-model-invocation: true
---

# Visual parity

**You own pixel-exact equivalence. The baseline is the spec. You do not touch it.** Verify by image diff, not by eye.

1. Establish the baseline before migration. Capture the current component across its states and the target when comparing two implementations. Record the revision, fixture, viewport, scale, fonts, theme and animation state. Repeat a capture to establish that the baseline is stable. No baseline, no parity claim.
2. Freeze the harness and reference images. No baseline tampering, relaxed thresholds, new masks or component restructuring just to make a diff pass. If the baseline looks wrong or nondeterministic, stop and report the discrepancy.
3. Migrate shared primitives first. Move one assigned component at a time, checking all affected consumers before proceeding.
4. Capture each state on the same surface under the same conditions. Run an image diff. A nonzero diff is a fail. Trace the changed pixels to layout, rendering or state, correct the cause and repeat. Keep the reference, candidate and difference image for each unresolved mismatch.
5. Rerun the complete affected set on the final change to catch regressions introduced by later components. Keep the per-state pixel differences with the baseline and capture settings.
