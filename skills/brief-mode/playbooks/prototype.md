# Prototype

**No PR.** You own the design decision, not the code. The prototype is a throwaway instrument. Speed over polish. The rigor is in picking the right design cheaply.

1. Scope the decision: layout, interaction, density, behavior, timing or approach. Name the observation that would change the recommendation. No decision means no prototype.
2. Gather references when the design space is open. For a visual question, summarize themes, palettes and layouts. Skip when the direction is set.
3. Build in an isolated scratch directory inside the assigned worktree, separate from production source. For a visual decision, use vanilla HTML/CSS/JS or the lightest stack that renders the idea. For behavior or timing, use the smallest script that exercises the question. No production scaffolding or speculative abstractions.
4. For an open design, try two or three genuinely different alternatives. Build visual variants behind one switcher (buttons or a keypress), each variant labeled. For behavior or timing, run each against the same inputs.
5. Verify on the matching surface. Screenshot each visual variant and drive the interaction. For a behavioral or timing decision, observe the thing you are deciding by logging the timing, printing the output or watching the render. The observation is the test here. Distinguish a rough observation from a benchmark claim.
6. Present tradeoffs and a recommendation. Say what the experiment cannot establish. Leave the production build to a separate brief.

**Report:** variants explored, screenshots or observed outputs, tradeoffs, recommendation and private scratch location. Label the artifact throwaway.
