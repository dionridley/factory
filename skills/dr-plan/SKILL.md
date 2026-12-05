---
name: dr-plan
description: Create, revise, or resolve open questions in an implementation plan file under `_project/plans/`. Use when the user asks for a plan file (for example by writing `/dr-plan`), asks for the next milestone of a roadmap to be planned, or asks to change or answer the open questions in an existing plan. Not for general planning discussion, brainstorming, or task lists that are not meant to become a plan file.
argument-hint: "[what to build] | [roadmap + milestone, or \"next\"] | [plan path + what to change] | [plan path + answer questions]"
allowed-tools: Read Write Edit Glob Grep AskUserQuestion
---

# Implementation plans

A plan is the agreement between the user and whoever carries out the work: what will be true when it is done, how anyone will know, and what was decided along the way. It is not a script. The model that executes the plan chooses its own tasks and tests, so a plan states outcomes, acceptance criteria and constraints, and leaves the steps out.

The user reads plans to steer the work and, afterwards, to audit it. Write for that reader: specific, short, and honest about what is not yet known.

You will be asked for one of three things. Work out which from the request.

- **A new plan**, from a description, from the conversation so far, or from a milestone of a roadmap.
- **A change to an existing plan**, when the request points at a plan file and says what to change.
- **Answers to a plan's open questions**, when the request points at a plan file and asks to resolve or answer its questions.

## Writing a new plan

Start from what is already in the conversation. If the user has been talking through the work with you, that discussion is the brief; do not make them repeat it. Ask a question before drafting only when a wrong guess would change the shape of the phases. Everything else that is unsettled goes into the plan as an open question, where the user can see it and answer it later.

Read enough of the codebase to describe the current state accurately and to make the acceptance criteria concrete. Use PRDs and research documents when the user points you at them. If the work comes from a roadmap, read "Planning a milestone from a roadmap" below before going further.

If the work asked for is too big for one plan, say so before drafting and offer a roadmap, which the `dr-roadmap` skill writes. Far more phases than a plan normally has, or several outcomes that could each ship without the others, are the signs. If the user still wants one plan, write it.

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

## Planning a milestone from a roadmap

A roadmap, in `_project/roadmaps/`, cuts a large body of work into milestones. Each milestone is planned by itself when its turn comes, and this is where that happens. The roadmap has already settled where the work is going and what binds every plan, so do not work the whole design out again. Plan the one piece.

**Find the roadmap.** Use the one the user named. Otherwise use the only roadmap whose `Status` line reads `in_progress`; if there are several, ask. A roadmap's standing is its `Status` line, not a folder.

- If it is `draft`, do not plan from it. Explain that it has to be approved first, offer to set its status to `in_progress`, and wait for the user to confirm in plain words.
- If it is `completed`, there is nothing left to plan from it.

**Find the milestone.** Use the one the user named. Otherwise take the first, in the map's order, that is ready:

- its status is `to do` or `part done`;
- every milestone it depends on is `done`;
- no plan already has it. Search all three plan folders for the roadmap's file name and read the `Roadmap` field of each plan that has it. For a milestone with parts, look for the first part no plan has;
- no question listed as blocking it is still open.

**If a plan in `completed/` names a milestone, and that milestone's Plans cell in the map does not show the plan's short name with `(done ...)`, the roadmap is out of date.** That plan's roadmap update was not made. A milestone that reads `part done` with the plan named in its cell is in order; go on to its next part. Do not plan the milestone again, and do not go on to a later one, which would be planned without the notes that update should have left. Stop, name the plan and the milestone, and tell the user that running `/dr-ship` on that plan's branch, or asking for its roadmap update to be made, puts the roadmap right.

A milestone marked `by hand` is not planned. If the next milestone in line is one, or waits on one, say that the roadmap is waiting on the user and stop. Tell the user which milestone you took and why, in a line.

**Read** the whole roadmap, then the milestone's own entry and its Notes, which earlier plans wrote for it. Besides the three most recent completed plans, read the Learnings of the three most recent completed plans that came from this roadmap. Do not read the plans of other milestones in full.

**Write the plan for that milestone and nothing more.**

- **The roadmap binds the plan.** Its constraints and decisions hold, and what it puts out of scope stays out. If the plan cannot respect one, that is a blocking question.
- **The plan supplies the detail.** The roadmap gives the outcome and the requirements the milestone delivers. The acceptance criteria, and the design behind them, are written here, against the code as it stands now.
- **Success criteria come from the milestone:** its "Done when" and the requirements it delivers, which the plan names by number.
- **Fill in the `Roadmap` field** in the plan's header: the roadmap's path, then the milestone, as `M3`, or `M4 part B` for one part of a milestone. Other skills search for this field, so keep to that form.
- **Write the "Roadmap update" section.** It names the roadmap and the milestone again, says that the plan is not ready to ship until the update is made, and lists every edit this plan must make to the roadmap when its final phase closes, so that the duty is recorded with the plan and finished with it. The template has the wording and the usual lines. Add anything specific that came up while planning, such as a question under Not yet specified that this milestone was expected to settle.
- **Do not edit the roadmap now.** The plan's header is what shows the milestone is taken.

**If the milestone is the wrong size or shape, stop and say so.** It may need far more than one plan, depend on something that is not done, or no longer make sense given what has been built. Do not quietly plan part of it, and do not re-cut the roadmap yourself. The roadmap changes through the `dr-roadmap` skill, in front of the user.

## Changing an existing plan

- **Completed plans are records.** Do not edit a plan in `completed/`; offer a new plan instead.
- **Closed phases are records too.** In a plan that is in progress, do not rewrite a phase that has a Result. New work on a plan whose phases are all closed is added as a follow-up phase at the end. If the requested change undoes work already closed, say so, and suggest moving the plan back to draft or writing a new plan.
- **Show the change before making it.** Summarise what will be added, changed and removed, and wait for the user to confirm, unless they have said to skip confirmation.
- **Keep the old version recoverable.** If the plan file is not tracked by git, save a copy beside it as `.<filename>.backup` before overwriting.

Change what was asked and leave the rest alone. Update the `Updated` date. Keep the file's name as it is, including when the plan moves between `draft/` and `in_progress/`; the date in the name changes only when the plan is completed.

## Answering open questions

Go through the blocking questions first, then the others. Put each question to the user with its options, using a structured question tool if one is available and plain text if not. When a question is answered, move it to the Decided list with the date and the reason, and update whatever part of the plan the answer changes.

## Limits

- Planning produces plan files and nothing else. Do not start implementing while planning, even if the plan looks ready. The one other edit it may make is setting a roadmap's status to `in_progress` when the user has confirmed that.
- A plan with unanswered blocking questions is not ready to execute. Say so when you report.
- A plan in `draft/` is not executed until the user moves it, or asks you to move it, to `in_progress/`.

## When you finish

Tell the user the plan's path, how many phases it has and which have a review plan of yes, how many blocking questions remain, and the next step. For a plan from a roadmap, name the roadmap and the milestone as well. If any criterion is marked `(needs the user)`, list those too, so the user knows the run will finish by asking them. A few lines is enough.
