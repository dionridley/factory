---
name: dr-plan
description: Create, revise, or resolve open questions in an implementation plan file under `_project/plans/`. Use when the user asks for a plan file (for example by writing `/dr-plan`), or asks to change or answer the open questions in an existing one. Not for general planning discussion, brainstorming, or task lists that are not meant to become a plan file.
argument-hint: "[what to build] | [plan path + what to change] | [plan path + answer questions]"
allowed-tools: Read Write Edit Glob Grep AskUserQuestion
---

# Implementation plans

A plan is the agreement between the user and whoever carries out the work: what will be true when it is done, how anyone will know, and what was decided along the way. It is not a script. The model that executes the plan chooses its own tasks and tests, so a plan states outcomes, acceptance criteria and constraints, and leaves the steps out.

The user reads plans to steer the work and, afterwards, to audit it. Write for that reader: specific, short, and honest about what is not yet known.

You will be asked for one of three things. Work out which from the request.

- **A new plan**, from a description or from the conversation so far.
- **A change to an existing plan**, when the request points at a plan file and says what to change.
- **Answers to a plan's open questions**, when the request points at a plan file and asks to resolve or answer its questions.

## Writing a new plan

Start from what is already in the conversation. If the user has been talking through the work with you, that discussion is the brief; do not make them repeat it. Ask a question before drafting only when a wrong guess would change the shape of the phases. Everything else that is unsettled goes into the plan as an open question, where the user can see it and answer it later.

Read enough of the codebase to describe the current state accurately and to make the acceptance criteria concrete. Use PRDs and research documents when the user points you at them.

Read the Learnings in the Retro of the three most recently completed plans in `_project/plans/completed/`, and apply the ones that bear on this work. The date at the start of each file name there is the day the plan was completed; a plan named with a number instead of a date is older than any dated one. A lesson that changed the plan is worth a line under Decided, so the user can see where it came from. Skip this quietly if there are no completed plans.

Use the template in `references/plan-template.md` (paths are relative to this skill's directory). Drop a section that would be empty, except the phase gate note, the Definition of Done, the phases and the Retro, which every plan carries. If the work is a bug fix, a migration or infrastructure change, a spike, or an AI feature, read `references/plan-shapes.md` first; those kinds of work need a few things a normal feature plan does not.

What makes a plan good:

- **Each phase leaves the codebase working.** The Definition of Done passes at every phase boundary, so the work can stop after any phase without leaving a mess. If a phase genuinely cannot do that, say so at the top of the phase and name the later phase that restores it.
- **Acceptance criteria are observable.** Someone who did not do the work should be able to check each one against the repository: a behaviour, a value, a test that exists and passes. "Login is implemented" is not checkable. "An invalid password returns 401 and does not create a session" is.
- **The executing model can check every criterion itself.** An approved plan runs from start to finish without the user, and a criterion that only the user can confirm makes the run wait for them. Where the user's judgment seems to be needed, such as whether a page still looks right, find a check the model can run in its place first: a screenshot comparison, a comparison of the rendered markup, a script that drives the page. Keep a user-only criterion only when no such check will do or the user has asked for one, and end it with `(needs the user)`.
- **Each phase stands on its own.** A reviewer will read one phase at a time. If a criterion depends on something another phase produces, say what it depends on in that phase.
- **Approach notes are for constraints and traps, not steps.** Record what the executing model could not work out for itself: a decision already made, an interface that must not change, an approach that was tried and failed. Leave out anything it would do anyway.
- **The Definition of Done names real commands.** Take them from `AGENTS.md` or the project's own configuration. If you cannot find them, ask once.
- **The review plan is a judgment about risk.** Set a phase's review plan to yes when it touches data schemas or migrations, authentication, permissions or input validation, shared modules or public interfaces, or anything where a mistake would be expensive to find later. Set it to no for small, isolated changes that the Definition of Done covers. The final phase is always reviewed, and the executing model may add a review if the real change turns out larger than expected.

Name the file `YYYY-MM-DD-short-name.md`. The date is today's, and the short name is a few lowercase words joined by hyphens. Plans are not numbered, because several people or agents may be writing plans in the same project at once.

- **The short name identifies the plan.** Its branch and its commits refer to it by that name, so it must differ from the short name of every plan in `_project/plans/draft/`, `in_progress/` and `completed/`. If the one you want is taken, choose another.
- **The date starts as the day the plan was created.** It changes once, to the day the plan is completed, when the file moves to `completed/`. The gate or shipping makes that change, not planning. The plan's `Created` field keeps the original date.

Write the plan to `_project/plans/draft/` unless the user asks for it to start in `in_progress/`. Take dates from the environment, never from memory.

## Changing an existing plan

- **Completed plans are records.** Do not edit a plan in `completed/`; offer a new plan instead.
- **Closed phases are records too.** In a plan that is in progress, do not rewrite a phase that has a Result. New work on a plan whose phases are all closed is added as a follow-up phase at the end. If the requested change undoes work already closed, say so, and suggest moving the plan back to draft or writing a new plan.
- **Show the change before making it.** Summarise what will be added, changed and removed, and wait for the user to confirm, unless they have said to skip confirmation.
- **Keep the old version recoverable.** If the plan file is not tracked by git, save a copy beside it as `.<filename>.backup` before overwriting.

Change what was asked and leave the rest alone. Update the `Updated` date. Keep the file's name as it is, including when the plan moves between `draft/` and `in_progress/`; the date in the name changes only when the plan is completed.

## Answering open questions

Go through the blocking questions first, then the others. Put each question to the user with its options, using a structured question tool if one is available and plain text if not. When a question is answered, move it to the Decided list with the date and the reason, and update whatever part of the plan the answer changes.

## Limits

- Planning produces plan files and nothing else. Do not start implementing while planning, even if the plan looks ready.
- A plan with unanswered blocking questions is not ready to execute. Say so when you report.
- A plan in `draft/` is not executed until the user moves it, or asks you to move it, to `in_progress/`.

## When you finish

Tell the user the plan's path, how many phases it has and which have a review plan of yes, how many blocking questions remain, and the next step. If any criterion is marked `(needs the user)`, list those too, so the user knows the run will finish by asking them. A few lines is enough.
