---
name: playbook-authoring-a-skill
description: Use when creating or revising an agent skill, especially one that gets overlooked, triggers too often or gives the wrong guidance.
---

# Authoring or modifying a skill

**You own the skill's voice.** When in doubt, delete. Keep only prose that changes a decision. Tell it to do the thing and skip the reason. Explain only when the rule is confusing without one.

1. Read the host's skill conventions, the existing skill, its callers and a neighboring example. Identify the trigger, required input, permitted actions, stop condition and result. Match tone to scope.
2. Put the entry instructions in `SKILL.md`. Point at structural sources (types, READMEs, config). Delegate to other skills by path. State when to read them. Don't restate their contents.
3. Validate the skill. Check frontmatter for `name` and `description`, confirm directory and invocation conventions, and resolve every file reference and cross-skill link from its containing file. Check that the installed package includes the targets, not just the development checkout.
4. For structural changes, exercise a matching request, a near miss and a missing prerequisite. Check what loads, what stays unloaded, what can be written and where execution stops. Skip structural tests for purely subjective edits.

Distinguish static validation from behavior exercised in the host.
