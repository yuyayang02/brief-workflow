# Explain the Number

- **Write the decision before you run.** Name the result that would change it, and the noise floor. Stop when the run-to-run spread is larger than the effect.
- **Ask "why not double?"** Name the resource or code path that bounds the result, from a profile or counters taken during a run. A guess from reading the code is not a limiter.
- **List what else the number could be measuring** (errors, skipped or cached work, code that never ran, an untuned side, noise, a piece too small to matter) and rule out each one with evidence.
- **Keep the run count, the spread, and the limiter with the number.** Report the revisions, workload, environment, units, order and what one sample represents.

For an eval result, ask whether every run did the task, whether the gap holds across trials and models, and whether the scenario matters.

## Performance checklist

Write the exact claim first. Read what the harness times, counts and ignores. Follow the brief's measurement protocol. When designing a comparison, use these controls:

1. **Limiter.** Profile separately from reported runs. Inspect CPU, I/O, waits and the load generator. If the generator saturates first, you measured the generator.
2. **Tuning.** Match production builds, flags, batching, pools, data, versions and cache state. An untuned side measures configuration, not the choice between implementations.
3. **Limits.** Compare throughput with available cores and bandwidth. Removing a step that took 10% of the run cannot improve throughput by more than about 11%. Check for a cache, a no-op or a bug when a result exceeds the bound.
4. **Errors.** Count failures, retries and non-success responses. Check output correctness. Rejections are often fast.
5. **Repeatability.** Check machine load. By default alternate A and B for at least five runs per side. Report median and range. A gap inside run-to-run variation is no measurable difference. A requested one-run estimate is not a comparison.
6. **Relevance.** Measure the path a user waits on at realistic sizes and concurrency. Show the microbenchmark's share of that path.
7. **Work done.** Confirm requests arrived, rows were written, bytes were read and results were consumed inside the timed region. Unawaited promises and unconsumed generators can time work that never happened.

Even a ballpark needs checks 4 and 7. Call a claimed win inconclusive when work, correctness, tuning or the limiter is unproven. Name the missing evidence rather than silently changing the assigned method.
