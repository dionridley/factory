<!-- dr-init managed block: start -->
## Project files

```
_project/
  plans/draft/         plans being written or revised; not approved for work
  plans/in_progress/   plans approved for work
  plans/completed/     finished plans, kept as records
  roadmaps/            roadmaps for work too big for one plan; each file's Status line says where it stands
  docs/                documentation written for this project
  research/            research on a topic, written as linked pages; open its index.html
  resources/           reference material, assets and other supporting files
```

Other folders under `_project/` are left as they are.

## Working with plans

1. **Never implement a plan that is in `draft/`.** Draft plans are for review and refinement only.
2. **Only work on plans in `in_progress/`.** Check which folder a plan is in before starting.
3. **If asked to work on a draft plan,** explain that it has to move to `in_progress/` first, offer to move it, and wait for explicit confirmation before moving anything.
4. **Work outside an existing plan needs explicit permission.** If a request is not part of a plan, ask before acting. A question is a request for information, not permission to act.
5. **Read the intent.** "Can you..." and "How would..." ask for information. "Please...", "Go ahead and..." and "Implement..." ask for action. When in doubt, ask.

While carrying out a plan:

- **Run an approved plan through to its last phase.** Do not stop between phases to report or to ask whether to continue. A check that only the user can make, such as how something looks to them, does not stop the work: note it, carry on, and ask about all such checks together after the last phase. The `dr-gate` skill lists the few things that do stop a plan part-way.
- **Close every phase with the `dr-gate` skill** before starting the next one, loading it again for each phase. It runs the checks, any independent review, records the phase's Result in the plan and commits the phase.
- **Work that comes up after the last phase has closed** goes into the plan as a follow-up phase and is closed the same way.
- **Ship with the `dr-ship` skill.** Do not push a plan's branch or open its pull request by hand.
- **Take dates from the environment,** never from memory.

## Working with roadmaps

A roadmap cuts a body of work too big for one plan into milestones. Each milestone is planned by itself, with `/dr-plan`, when its turn comes.

1. **Plan only from a roadmap whose `Status` is `in_progress`.** A roadmap's standing is that line in its header, not a folder.
2. **If asked to plan from a draft roadmap,** explain that it has to be approved first, offer to set its status to `in_progress`, and wait for explicit confirmation.
3. **Never move or rename a roadmap file.** Plans and other documents link to it by its path.
4. **Change what a roadmap says only through the `dr-roadmap` skill.** While carrying out a plan, the only edits to its roadmap are the ones listed under "Roadmap update" in the plan, which `dr-gate` makes when the final phase closes. A plan from a roadmap is not finished until they are made, and `/dr-ship` offers to make them if they were missed.
5. **Never mark a milestone done on your own judgment.** A plan marks its own milestone when it finishes; the user says when work done by hand is finished.

Commands: `/dr-roadmap` creates or changes a roadmap, `/dr-plan` creates or changes a plan, `/dr-gate` closes a phase, `/dr-ship` ships a finished plan, `/dr-research` researches a topic or adds to earlier research, and `/dr-init` sets up or refreshes this section.
<!-- dr-init managed block: end -->
