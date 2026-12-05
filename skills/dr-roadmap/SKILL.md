---
name: dr-roadmap
description: Create or change a roadmap file under `_project/roadmaps/`. A roadmap is the document for a body of work too big for one implementation plan; it states where the work is going, what every plan must respect, and the milestones that plans are written from. Use when the user asks for a roadmap (for example with `/dr-roadmap`), asks for a PRD or a spec for work that will take several plans, or asks to change a roadmap, answer its open questions, approve it, record a milestone that was done by hand, or say where one stands. Not for work that fits one plan, which goes to dr-plan, and not for writing the plans themselves.
argument-hint: "[what to build] | [roadmap + what to change] | [roadmap + approve, answer questions, mark a milestone done, or status]"
allowed-tools: Read Write Edit Glob Grep AskUserQuestion
---

# Roadmaps

A roadmap is for a body of work too big for one plan. It says where the work is going, what every plan along the way must respect, and how the work is cut into milestones. Each milestone is planned and built separately, with `dr-plan`, when its turn comes.

It has two readers. The user reads it to steer the work. The planner reads all of it every time a plan is written from it, so that it is handed its piece and the rules around that piece without working the whole design out again. Write for both: say what must be true and why, leave out how, and be honest about what is not yet known.

A roadmap does not hold the detail of a feature. Screens, fields, interfaces and acceptance criteria are written by the plan for a milestone, at the time, against the code as it then stands. Detail written months early is wrong more often, and every later plan inherits the mistake.

You will be asked for one of these. Work out which from the request.

- **A new roadmap,** from a description or from the conversation so far.
- **A change to a roadmap,** including answers to its open questions.
- **Approval,** when the user says a draft roadmap is ready to be planned from.
- **A milestone done by hand,** when the user says work outside a plan is finished.
- **Where a roadmap stands,** when the user asks what is done and what is next.

## Is it big enough for a roadmap?

If the work described would fit one plan, say so and offer a plan instead. A roadmap for one plan's worth of work is one more document to keep true. If the user still wants the roadmap, write it.

## Writing a new roadmap

Start from what is already in the conversation; do not make the user repeat it. Ask a question before drafting only when a wrong guess would change how the work is cut or ordered. Everything else that is unsettled goes into the roadmap as an open question or under Not yet specified.

Read enough of the codebase to describe the starting point accurately. Milestones drawn without reading the code are drawn in the wrong places. Use research and other documents when the user points you at them.

**Agree the milestones before writing the file.** Show them as ordinary output, one line each: the outcome, what it depends on, and whether it is one plan, more than one, or done by hand. Add what you plan to leave out of scope and what you plan to leave unspecified. Then ask once whether to go ahead, with a structured question tool if one is available and plain text if not. Offer: go ahead, adjust, or cancel. The cut is the part of a roadmap that is most expensive to get wrong, so it is the part the user sees first.

Then write the file from the template in `references/roadmap-template.md` (paths are relative to this skill's directory). Drop a section that would be empty, except the Destination and the Milestones.

## What goes in it

- **Destination.** What will be true when all of it is done, for whom, and why. Specific enough that someone could tell whether the work arrived.
- **Starting point.** What exists today and where it is, including work already done, so that no milestone plans it again.
- **Out of scope.** What the work will not do, including things a reader would expect it to, each with a reason.
- **Constraints and decisions.** What every plan must respect, each with its date and reason. A planner follows these without reopening them.
- **Requirements.** What must be true when the work is done, numbered R1, R2 and so on. Write as many as the work has. Each one states a single thing that a user or the system must be able to do, or a property the result must have, and names the milestone that delivers it. Leave the design of it to the plan. Before you finish, check that every requirement names a milestone.
- **Not yet specified.** What is known to be unclear, and which milestone is expected to settle it. Do not invent detail to fill a gap; name the gap.
- **Open questions.** A blocking question says what it blocks: approval of the roadmap, or the planning of one milestone.

What only one milestone needs belongs in that milestone's plan, not here.

## Cutting milestones

Each milestone will be handed to a planner by itself, so cut the work with that in mind.

- **A milestone is an outcome,** with a line saying how anyone will know it is done. "The API" is a layer. "A repository can be added from the browser" is an outcome.
- **It can ship without the ones after it.** Once it is merged, the project works and something new is true, even if no later milestone is ever built.
- **It cuts through every layer it needs.** A milestone named after a layer is a warning. Wide refactors and migrations are the exception.
- **It is usually the size of one plan:** one branch, one pull request a person can review, and a handful of phases; three to six is typical. A milestone that would be a single small phase usually belongs with a neighbour.
- **Sometimes it takes two plans.** Say so in the map, and give each part a letter and a line saying what it covers. A milestone that looks like three plans or more is usually two milestones.
- **An unknown that could change later milestones gets its own milestone, ahead of them.** A spike that answers the question is a milestone.
- **Dependencies are stated,** and the order of the map follows them.
- **The next one or two are sharp; later ones may be rough.** A later milestone can be a name and an outcome until its turn comes. What is further off than that goes under Not yet specified.
- **Work done by hand is a milestone too,** when later milestones wait on it: a design made in a design tool, a decision from someone outside, an account to be set up. Its Plans cell says `by hand`, and its "Done when" names the thing delivered and where it will be.

## The file

Name it `YYYY-MM-DD-short-name.md` and write it to `_project/roadmaps/`. The date is today's, taken from the environment, and the short name is a few lowercase words joined by hyphens, different from every other roadmap's.

- **The file never moves and is never renamed.** The date stays the day the roadmap was created, unlike a plan's, which changes when the plan is completed. Plans and other documents link to a roadmap by its path, and those links must keep working.
- **Where a roadmap stands is its `Status` line:** `draft`, `in_progress` or `completed`. There are no folders for this. A plan is the other way round: its folder says where it stands.
- **A roadmap starts as `draft`.** Plans are written only from a roadmap that is `in_progress`.

## The map

The table under Milestones is the record of what is finished. Keep one row per milestone, in the order the work should be done.

- **Status** is one of `to do`, `part done`, `done` or `dropped`. `part done` is for a milestone with more than one plan, when some have finished.
- **Plans** says how the milestone will be built: `one`, the letters of its parts (`A, B`), or `by hand`. When a plan finishes, its short name and the date go there, for example `add-repo-form (done 2026-12-10)` or `A: sync-engine (done 2026-12-10), B`.
- **A plan that is being written or carried out does not appear in the map.** It is found from the plan's own header, which names the roadmap and the milestone.

Three hands write to a roadmap, and each has its own part:

- **This skill, with the user,** writes and changes everything a roadmap says about the work.
- **A plan, when its final phase closes,** makes the edits listed in its own "Roadmap update" section: it marks itself done in the map and adds notes for later milestones. The `dr-gate` skill does that, and `dr-ship` checks it and offers to make the update if it was missed. Nothing else in the roadmap is touched while a plan is carried out or shipped.
- **The user decides when hand work is done.** Never mark a milestone done on your own judgment.

## Changing a roadmap

- **Show the change before making it.** Summarise what will be added, changed and removed, and wait for the user to confirm, unless they have said to skip confirmation.
- **Record it.** Add a dated line under Changes saying what changed and why, and update the `Updated` date. Answers to open questions go under Constraints and decisions with the date and the reason.
- **Finished milestones are records.** Do not rewrite a milestone that is `done`, or the finished part of one that is `part done`.
- **Open milestones can be re-cut:** split, merged, reordered or reworded, as the work teaches you things. Check first whether a plan already names the milestone, by searching `_project/plans/` for the roadmap's file name. If one does, say so, because that plan may need to change too.
- **Numbers are never reused or renumbered.** Plans cite `M3` and `R7`. A dropped milestone keeps its row with the status `dropped`, and a dropped requirement keeps its line, marked `(dropped YYYY-MM-DD)`. A new milestone takes the next unused number wherever it sits in the order.
- **Notes are added to, never rewritten.**
- **A completed roadmap is a record.** More work is a new roadmap that names the old one under `Related`.
- **Keep the old version recoverable.** If the roadmap file is not tracked by git, save a copy beside it as `.<filename>.backup` before overwriting.

## Approving a roadmap

Change `Status` from `draft` to `in_progress` only when the user says so in plain words. If questions that block approval are still open, say so first and ask whether to answer them or approve anyway. There is no separate review step: each plan written from the roadmap is approved by itself.

## A milestone done by hand

When the user says a hand milestone is finished, check what its "Done when" names as far as you can, for example that the file exists. Then set its status to `done`, write `by hand (done YYYY-MM-DD)` in its Plans cell, and add a note saying where the result is. Add to the Notes of later milestones anything they need from it.

If every milestone is now `done` or `dropped`, set the roadmap's `Status` to `completed` and tell the user.

## Where a roadmap stands

Read the map, then search the three plan folders for plans whose header names this roadmap. Report each milestone in a line: done, and by which plan; being planned or built, by which plan and in which folder; ready to plan; waiting, and on what. Say which milestone is next. If a plan in `completed/` names a milestone whose Plans cell does not show that plan's short name with `(done ...)`, say that the roadmap is out of date and that running `/dr-ship` on that plan's branch puts it right. Change nothing.

## Limits

- This skill writes roadmap files and nothing else. It does not write plans, change code or make commits.
- It does not plan a milestone. When the user wants the next one built, that is `dr-plan`.

## When you finish

Tell the user the roadmap's path and status, how many milestones it has and which is first, how many blocking questions remain, and the next step: answer the questions, approve the roadmap, or plan the first milestone with `/dr-plan`. A few lines is enough.
