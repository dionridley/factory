# Factory

Factory is a Claude Code plugin for planned work with coding agents. You agree a plan with the model, the model carries it out phase by phase, and every phase is checked, independently reviewed where it matters, and written up in the plan before the next one starts.

The aim is guardrails without ceremony. A plan states outcomes and acceptance criteria and leaves the steps to the model. In return, the model records how it checked each criterion, so you can audit the work afterwards without having scripted it.

## Status

Early draft, version 0.1.0. It has been run on throwaway projects and one real project. It is built for Claude Code first. Codex support is planned and not done. The research skill is a first draft and has been run on one real topic. The roadmap skill is a first draft and has not been used on real work.

## What is in it

| Skill | What it does |
|---|---|
| `/dr-init` | Sets up a project: creates the `_project/` folders and writes the plan rules into `AGENTS.md`. |
| `/dr-roadmap` | Writes a roadmap for work too big for one plan: where it is going, what every plan must respect, and the milestones that plans are written from. Also changes one, approves it, and says where it stands. |
| `/dr-plan` | Writes a plan file, changes one, or works through a plan's open questions. Asked for the next milestone of a roadmap, it picks it and plans it. |
| `/dr-gate` | Closes a phase: runs the plan's checks, runs independent review, writes the phase's Result into the plan and commits the phase. The model calls this itself while it works. |
| `/dr-ship` | Ships a finished plan: checks it is ready, pushes the branch and opens a pull request written from the plan. |
| `/dr-research` | Researches a topic on the web and writes it up as linked HTML pages you read in a browser, or goes deeper on earlier research. |

| Agent | What it does |
|---|---|
| `phase-verifier` | Checks a phase's acceptance criteria against the repository, with a fresh context. Reports only. |
| `code-reviewer` | Reviews a phase's changes for bugs, test quality and departures from guidelines. Reports only. |

## Install

Load it for one session from a terminal:

```
claude --plugin-dir "path/to/factory"
```

Or install it, from inside Claude Code:

```
/plugin marketplace add path/to/factory
/plugin install factory@factory
```

After editing a skill or agent, start a new session so the change is picked up.

## How a plan runs

1. **Set up the project once.** Run `/dr-init` in the project root and commit what it creates. Run it again after updating the plugin, to refresh the rules it wrote.
2. **Write a plan.** Talk the work through with the model, then run `/dr-plan`. The plan is written to `_project/plans/draft/`.
3. **Answer its questions.** Ask the model to go through the plan's open questions with you.
4. **Approve it.** Ask the model to move the plan to `in_progress/` and start. Draft plans are never carried out.
5. **Let it run.** The model works through every phase without you. It stops part-way only when it cannot go on without you, for example when it believes one of the plan's checks is wrong or the work goes beyond the plan. Anything only you can confirm, such as how a page looks, is collected and asked once at the end.
6. **Ship it.** Run `/dr-ship`, or say "ship this". You merge the pull request yourself.

## Work too big for one plan

A plan is one branch and one pull request. Work bigger than that gets a roadmap first. Run `/dr-roadmap` with what you want built. The model reads the code, shows you the milestones it proposes, one line each, and asks once before writing the file.

A roadmap holds what more than one plan needs and no more: the destination, the starting point, what is out of scope, the constraints and decisions every plan must respect, numbered requirements, and a map of milestones. It does not hold the detail of a feature. That is written by the plan for each milestone, when its turn comes, against the code as it then stands.

1. **Approve the roadmap.** It starts as a draft. Tell the model it is approved, and its status becomes `in_progress`. Plans are written only from an approved roadmap.
2. **Plan the next milestone.** Run `/dr-plan next milestone`. The model takes the first milestone that is not done, whose dependencies are done and that no plan already has, reads the roadmap, and writes a plan for that one piece.
3. **Run and ship the plan as usual.** The plan lists what it owes the roadmap. When its final phase closes, the model marks the milestone done in the map and leaves notes for the milestones after it, in the same commit as the Retro. `/dr-ship` checks that this was done. If it was not, it offers to do it there and then, and warns against shipping without it, because a milestone the roadmap still shows as open gets planned a second time. The roadmap on your default branch changes when you merge the pull request.
4. **Repeat** until every milestone is done.

A milestone is usually one plan. It can be two, each named in the roadmap, and it can be work you do by hand, such as a design, that later milestones wait for. You tell the model when hand work is finished. To change a roadmap, or to ask where one stands, use `/dr-roadmap` again.

A project can hold any number of roadmaps, and a plan does not need one.

## Research

Run `/dr-research` with what you want to know, or ask in plain words for research to be written up and kept. If you ask only for something to be researched, the model first asks whether you want it written up or answered in the conversation. When the model starts the skill itself, Claude Code may ask you to approve loading it, depending on your permission mode. The model shows a short outline of the questions and pages it plans, asks once whether to go ahead, and then works to the end.

The result is a folder under `_project/research/` that you open in a browser, starting at its `index.html`. A narrow question gets a page or two; a broad topic gets a home page, chapters, and links between pages and back to the home page. Pages are plain HTML with one stylesheet beside them: no scripts, nothing loaded from the internet, light and dark mode following your system, and diagrams drawn as SVG. A folder can be moved or shared as it is.

Every claim that matters carries a link to its source, numbers are marked as measured or estimated, and the home page says what the research did not cover. To add to research later, point `/dr-research` at its folder and say what to go deeper on.

Plans stay in markdown. They are working files that the model edits and re-reads all through a run, and markdown is cheaper and safer for that. Research is written for a person to read, which is where HTML pays for itself.

## What a project looks like

```
_project/
  plans/draft/         plans being written or revised
  plans/in_progress/   plans approved for work
  plans/completed/     finished plans, kept as records
  roadmaps/            roadmaps for work too big for one plan
  docs/                documentation written for the project
  research/            research on a topic, as linked pages; open index.html
  resources/           reference material and other supporting files
```

Plan files are named `YYYY-MM-DD-short-name.md`. The date is the day the plan was created, and changes to the day it was completed when the plan moves to `completed/`. The short name identifies the plan: its branch is `plan-short-name` and its commits end in `(plan short-name)`.

Roadmap files are named the same way, but they never move and their date never changes: it is the day the roadmap was created. A roadmap's standing is the `Status` line in its header (`draft`, `in_progress` or `completed`), so that a link to a roadmap from a plan or a document keeps working.

## What the gate guarantees

- **Checks run on every phase.** The plan's Definition of Done (tests, lint, typecheck) must pass before a phase closes.
- **Every phase has a written Result.** It records what changed, how each criterion was checked, what could not be verified, and where the work departed from the plan.
- **Risky phases and the final phase are reviewed independently.** Two agents review in parallel, and every finding is recorded with what was done about it. In Claude Code the final phase also gets the built-in code review.
- **One commit per phase,** each with a short list of what changed, so a squash merge can build its message from them. Nothing is pushed until you ship.
- **Nothing ships with loose ends unnoticed.** An unresolved finding, an unmet criterion or a failing check holds up shipping until you decide.

## Requirements

- Claude Code
- git
- The GitHub CLI (`gh`), signed in, if you want `/dr-ship` to open pull requests. Without it, `/dr-ship` pushes the branch and shows the description for you to paste.
- Web search and page fetching, for `/dr-research`. It refuses to write research from memory.

## Running without interruptions

A plan can only run unattended if Claude Code does not stop to ask permission for commands. The skills pre-approve the git and `gh` commands they run themselves, for both the Bash and the PowerShell tool. They cannot pre-approve your project's own test, lint and typecheck commands, because those differ in every project. Allow those in the project's Claude Code settings, or run in a permission mode that does not prompt for them.

## Working notes

`NOTES.md` records the design decisions behind the plugin, what has been tested and what has not.
