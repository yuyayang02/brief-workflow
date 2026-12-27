# Prove It Works

Verify every output by checking the real thing directly: run the feature, read the actual value, inspect the diff. Proxies (file mtimes, self-reports, cached output, "it compiles") do not count. When a check fails, suspect the observation method before the system.

Prefer a reproducible check over a one-time look. Script it when manual inspection is unreliable or the comparison needs repeating.

Record the input, expected and observed result, and how to repeat the check. Name missing evidence explicitly. A successful build does not show a user's failing operation now succeeds.
