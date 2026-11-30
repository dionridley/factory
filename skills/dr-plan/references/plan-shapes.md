# Plan shapes

Most plans are ordinary feature work and use the template as it is. Four kinds of work need something extra, or something less. Use your judgment about which applies, and say which shape you chose in the plan's `Shape` field. If the work changes shape partway through (a bug fix that turns out to need a data migration), revise the plan to the right shape.

## Bug fix

Usually one phase. Keep the Summary and Current state to what is broken, how it reproduces, and the impact.

- The fix starts with a test that fails because of the bug.
- One acceptance criterion is that this test fails without the fix and passes with it.
- The cause the plan is targeting is an assumption. Mark it "(unconfirmed)" until the failing test shows it.

## Migration, infrastructure change or large refactor

The risk is whether the change lands safely in a running system, so the plan carries more about state and reversal.

- **Rollback plan.** Add a `## Rollback plan` section before the phases: what it takes to undo the work at each phase boundary, and how the rollback was or will be rehearsed. A migration plan without one is not ready.
- **Point of no return.** State the moment after which rollback means restoring from a backup. Write the stop into the phase where it happens, as its first approach note: the executing model must ask the user before crossing it. The executing session reads only the plan, so an instruction that lives anywhere else will not reach it.
- **Entry conditions.** Where a phase depends on outside state (a snapshot taken, a feature flag set, a maintenance window agreed), list it at the top of that phase.
- **Verify in production.** End with a phase that checks the live result: row counts or checksums against a baseline taken beforehand, and error rates over a stated window.
- **Interim states.** These are more common here. If a phase must leave the Definition of Done failing, say so at the top of the phase and name the phase that restores it.

## Spike

A spike produces an answer, not shipped code.

- Replace `Success criteria` with `Questions to answer`. Each is a specific question that evidence can settle.
- Set a time-box in the header. If there is no clear signal by then, the spike stops and reports what it found.
- The Definition of Done is relaxed: spike code is thrown away by default, so tests and lint are not required. Each phase still closes with a Result that says what was observed.
- The Retro holds the findings and a recommendation: build it, rework it, drop it, or run another spike.
- The final review is the verifier alone, checking that each question has an answer backed by evidence. The code is not reviewed.
- Code that survives a spike is brought up to the full Definition of Done by a follow-up plan.

## AI feature

Work that calls a language model needs a way to tell whether the output is good before any of it is built.

- The first phase sets up evaluation: the dimensions that matter, a threshold for each, a test set, and how each dimension is measured.
- Model and prompt choices come after that, with scores recorded against the evaluation.
- Prompts live in files under version control, not inline in code.
- Acceptance criteria include the evaluation thresholds, a cost or latency budget, and behaviour on inputs the feature should refuse or cannot answer.
