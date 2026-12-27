---
name: playbook-feature
description: Use when adding a capability or intentionally changing how an existing one works, including when the user asks to implement an idea discussed earlier without restating it.
---

# Feature

Trace the path from entry point to observable result. Identify the current contract, who consumes it, what changes and what must not change.

Choose the data shape before writing logic. Across boundaries, consider signatures, ownership and what callers must know. Prefer one owner per fact. For a contested design, test the strongest objection against plausible alternatives. Leave unresolved product choices to the user.

Start with prerequisites that unblock the rest. Separate independent changes, but keep coupled changes together when splitting would break a contract. Isolate independent state before serializing writes.

Build the smallest verifiable end-to-end slice. Check upstream-derived files against their source. When changing a shared primitive, trace and verify affected consumers and flag any required changes outside scope.

Exercise the real surface with concrete inputs. Check the main path, failures and existing behavior at risk. A test on a different surface is not a pass.
