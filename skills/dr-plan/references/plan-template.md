# Plan: [Plan name]

- **Status:** draft
- **Created:** YYYY-MM-DD
- **Updated:** YYYY-MM-DD
- **Shape:** [feature | bug fix | migration | spike | AI feature]
- **Related:** [PRD or research path, or "none"]

> **Phase gate.** Close every phase with the `dr-gate` skill before starting the next one, invoking it afresh for each phase. It runs the Definition of Done, runs independent review where needed, and writes that phase's Result into this file. Work added after the last phase has closed goes in as a new follow-up phase, closed the same way. If the skill is not available in your session, stop and tell the user instead of closing the phase yourself.

## Summary

[One to three paragraphs: what is being built, why, and the shape of the approach. A reader who stops here should know what this plan is for.]

## Current state

[What exists today that this work changes or builds on. For new work, say so and describe what it plugs into.]

## Decisions and open questions

### Blocking

[Questions that must be answered before the plan can be executed. Give the options for each.]

- [Question] Options: [A] / [B]

### Open

[Questions that can be answered during the work.]

- [Question]

### Decided

[Answers, each with the date and the reason. Starts empty unless decisions were made while planning.]

- YYYY-MM-DD: [Decision] because [reason]

## Assumptions

[What the plan takes for granted. Mark any you have not confirmed against the code or with the user as "(unconfirmed)".]

- [Assumption]

## Success criteria

[Plan-level outcomes. These are ticked when the final phase closes, each with a note of how it was confirmed.]

- [ ] [Outcome]

## Definition of Done

[Commands that must pass at the end of every phase. Use the project's real commands.]

- Tests: `[command]`
- Lint: `[command]`
- Typecheck: `[command]`

## Phases

### Phase 1: [Name]

**Outcome:** [What is true when this phase is finished.]

**Acceptance criteria:**

- [An observable result someone else could check against the repository]
- [Another]

**Approach notes:** [Optional. Constraints, decisions already made, known traps. Not a step list.]

**Review plan:** [yes | no], because [reason]

<!-- dr-gate writes this phase's Result here when the phase closes. Do not add one by hand. -->

### Phase 2: [Name]

[Same structure. The final phase is always reviewed, whatever its review plan says.]

## Retro

<!-- Written when the final phase closes. -->

### What worked

### What didn't

### Learnings
