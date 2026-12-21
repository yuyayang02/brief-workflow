# Migrate Callers Then Delete Legacy APIs

When replacing an internal API, migrate callers and delete the old API in the same wave instead of preserving compatibility layers.

**When this applies:**
- No external users depend on backward compatibility
- The project can absorb coordinated breaking changes
- The new API is part of a simplification or refactor initiative

Trace callers before changing the signature. Check imports, re-exports, registrations, examples and string references after the move. Update tests to assert the new contract, and delete tests that only protect pre-refactor implementation details.

If a caller cannot migrate within the mandate, report the dependency before breaking it. Do not silently turn an internal migration into a public compatibility decision.
