# Working notes

Draft successor to the `project-management` bundle in `dionridley/ai-tools` (cloned beside this folder as `ai-tools/`, read-only reference). Started 2026-11-27. All four skills and both agents were smoke-tested on throwaway projects, and two plans have been run and shipped on a real project (see "Testing notes"). The smoke-test fixtures and logs live outside this repository and describe earlier behaviour. `dr-research` was added on 2026-12-02 as a first draft and has been run once, on a real project, on 2026-12-03. `dr-roadmap` was added on 2026-12-03 as a first draft, with changes to `dr-plan`, `dr-gate`, `dr-ship` and `dr-init`; none of it has been used on real work.

## What is in this draft

| File | What it is |
|---|---|
| `skills/dr-roadmap/` | Create, change, approve and report on a roadmap: the document for work too big for one plan, with the milestones that plans are written from. Replaces the old `dr-prd`. First draft. |
| `skills/dr-plan/` | Create, revise and answer questions in a plan, including a plan for the next milestone of a roadmap. Replaces the old CREATE, REFINE and QUESTION RESOLUTION modes. |
| `skills/dr-gate/` | Closes a phase: Definition of Done, independent review, written Result, commit. New. |
| `skills/dr-init/` | Creates the `_project/` folders and writes one managed block into `AGENTS.md`; replaces the older plugin's sections when it finds them. |
| `skills/dr-ship/` | Readiness check, ship report, close-out, push and pull request; asks only when something holds up shipping. Replaces the old `dr-ship` and `dr-plan`'s SUMMARY mode. |
| `skills/dr-research/` | Researches a topic and writes it up as linked HTML pages under `_project/research/`, or goes deeper on earlier research. Replaces the old `dr-research`. First draft, run once. |
| `agents/phase-verifier.md` | Checks a phase's acceptance criteria against the repository. Replaces `plan-verifier`. |
| `agents/code-reviewer.md` | Reviews the phase's changes for bugs, test quality and guideline departures. New. |

## Agreed with the user

Decided on 2026-11-27 unless an entry gives another date.

**Scope**

- **Harnesses.** Must work fully in Claude Code and ideally fully in Codex. Pi is not a design constraint; a later installer may adapt the skills for it.
- **The plugin is named Factory** (decided 2026-11-30), with the plugin id `factory`. Agent names are referenced as `factory:phase-verifier` and `factory:code-reviewer` in `dr-gate`.
- **Names.** The skills keep the names `dr-plan` and `dr-gate`. The old `project-management` plugin should not be enabled alongside this one, because its skill names collide; the user removes it from their own configuration (see "Project setup").
- **The general `AGENTS.md` rules stay** (no executing drafts, ask before acting outside a plan).
- **Keep the organisation and the Retro.**

**The gate**

- **Per-phase gates stay.** Moving checks to ship time by default was rejected.
- **Definition of Done runs on every phase.**
- **A written phase Result replaces self-review and pre-scripted task and verification checkboxes.** The model chooses its tasks and tests, and records how each criterion was checked, what was not verified, deviations, and the review status. Reason: the user wants to audit the model's diligence without scripting its work.
- **The gate lives in a separate `dr-gate` skill,** not copied into every plan. Each plan has a one-line note telling the executing model to close phases with it, and to stop if the skill is missing. Results are still recorded in the plan.
- **One commit per closed phase,** on a branch created automatically if the work started on `main`. Nothing is pushed until shipping.

**Review**

- **Two independent agents in parallel,** reporting to the main agent, which decides what to do and records an outcome per finding. Test-quality checks belong to the code reviewer, not a third agent.
- **Review cadence.** On significant phases and always on the final phase. The executing model may add a review based on the real change and may never drop a planned one.
- **Reviewer model follows the session.** Opus when the session is on Opus or Fable, Sonnet for anything else. The agent files default to Opus and `dr-gate` passes `sonnet` otherwise.
- **Review effort follows the session,** for both agents and for the built-in `/code-review`.
- **Use both code reviewers.** `factory:code-reviewer` runs at every reviewed phase. At the final phase in Claude Code, `dr-gate` also runs the built-in `/code-review` over the whole plan's changes as a second, independently built reviewer.
- **The main agent may overrule the reviewers,** including a failed criterion or a blocking finding. Each rejection is recorded in the Result with the reason, and rejected failures and blocking findings are listed for the user when the plan finishes.
- **No fallback to self-review.** If the reviewers cannot be started, the model retries once and then asks the user.

**Project setup**

- **`dr-init` creates `_project/plans/` (draft, in_progress, completed), `_project/docs/`, `_project/research/` and `_project/resources/`.** `research/` was added on 2026-12-02 with `dr-research`, and `_project/roadmaps/` on 2026-12-03 with `dr-roadmap`. There is no `prd/` folder; an existing one is left alone.
- **If a root `CLAUDE.md` exists, `dr-init` offers to add an `@AGENTS.md` line to it** and nothing more. The old move-and-delete behaviour is gone.
- **Every folder `dr-init` manages always holds a `.gitkeep`** (decided 2026-12-01 for the five folders of that day; `research/` and `roadmaps/` make seven). `dr-init` adds the file to any of them that lacks one, including a folder that already exists and holds files, so that a folder which empties out later stays in git. Not yet tested; the `init-tests` checker expects the earlier behaviour.
- **The plan rules are written in a plain voice** (decided 2026-12-01). All five of the old rules are carried over in substance, without the "IMPORTANT" heading, the "STRICT ADHERENCE REQUIRED" banner or the capitals. If a real run shows the model ignoring a rule, strengthen that one rule.
- **The model may invoke `dr-init`** (decided 2026-12-01); the old one was explicit-only. The skill shows its changes and asks before writing anything, which covers a mistaken start.
- **`dr-init` does not disable the old `project-management` plugin.** The user removes it from their own Claude configuration.

**Follow-up work**

- **Work after the last phase closes goes in as a follow-up phase** (`Phase N: Follow-up: ...`), added to the plan before any code changes and closed through the gate like any other phase. The findings it settles are marked `; resolved in Phase N`. Closed phases are not otherwise edited.

**Shipping**

- **The model may invoke `dr-ship`.** A plain "ship this" goes through the same checks and report as `/dr-ship`. Reason: with the skill explicit-only, a plain request made the model push by hand with no report.
- **`dr-ship` does not ask for confirmation when nothing holds up shipping** (decided 2026-11-30). The request to ship is the approval; the report is printed and shipping proceeds. It still asks when something holds up shipping, and on `main` or `master`. Reason: on the first real run the user called `/dr-ship` and was then asked "Ship it?", which confirmed the same request twice.
- **Uncommitted changes do not make `dr-ship` ask** (decided 2026-12-01). They are never added to a commit. The ship report lists them, and the closing report names each file again under LEFT OUT, so the user can see what stayed out of the pull request without scrolling back.
- **An approved plan runs to its last phase without the user** (decided 2026-11-30). `dr-gate` lists the only reasons to stop mid-plan; anything else that needs the user is collected and asked once at the end. Shipping remains a separate request.
- **Every phase commit carries a list of what changed** (decided 2026-11-30), so that GitHub's default squash-merge message, which is built from the branch's commit messages, is usable without pasting. Reason: on the second real run the default was only the two phase subject lines, and the message `dr-ship` printed had to be pasted by hand.
- **`dr-ship` always shows a combined commit message as well** (decided 2026-12-01): a Title and a Body of up to 20 `* ` lines, in separate fences, at the end of every ship and from `/dr-ship summary`. The user pastes it at merge time when they prefer it to the default built from the phase commits. I had removed it from the normal ship on 2026-11-30 without being asked; the user wants it shown.
- **Any deferred finding that is not marked resolved holds up shipping,** whatever its severity, and keeps the plan in `in_progress/` at the final gate. A finding not worth acting on is rejected with a reason, not deferred.

**The planner**

- **The create flow is a description of a good plan, not a scripted procedure.** Keyword-based plan-type detection, the confirm prompt, slug rules and the fixed completion message are gone. The model picks the plan shape and states it; the four special shapes survive as guidance in `plan-shapes.md`.
- **The model decides when `dr-plan` fires,** from the skill's description. There is no Trigger Validation check. Watch for misfires in testing.
- **Planning effort is inherited from the session,** not forced to `max`.
- **`dr-plan` reads the Learnings of the three most recent completed plans** and applies the relevant ones.
- **Changing a plan keeps the guardrails only.** Kept: completed plans are not edited, a change summary and confirmation before overwriting, a backup when the file is not tracked by git, a warning when a change undoes closed work. Dropped: old-template detection and migration, `--no-confirm` parsing, the Refinement History section.
- **Assumptions are a plain list** with "(unconfirmed)" marks.
- **Plan files are named `YYYY-MM-DD-short-name.md`, not numbered** (decided 2026-11-29). The date is the day the plan was created, and changes to the day it was completed when the file moves to `completed/`. Reason: numbers collide when several people or agents write plans in one project at once, and completion dates still record the order plans finished in.

**Roadmaps (`dr-roadmap`)**

Decided on 2026-12-03, after research into how people write specs and manage milestones for coding agents (kept outside this repository, in the parent folder's `_project/research/2026-12-03-specs-and-milestones-for-agents/`) and a review of the old `dr-prd` skill and the 21 PRDs written with it.

- **The PRD is replaced by a roadmap.** One file for a body of work too big for one plan. It holds what more than one plan needs: the destination, the boundaries, and the milestones. The detail of a feature is written by the plan for its milestone. The user's reasons: the old PRDs were cumbersome, and a planner should be handed its piece without working the whole design out each time.
- **The name is "roadmap".**
- **A milestone is usually one plan, and may be more.** One should be the common case.
- **A roadmap can hold work done by hand,** such as a design made in a design tool, that later milestones wait on. It can also record work that already exists when the roadmap is written.
- **Requirements are numbered, and each names its milestone.** There is no rule that the list be short: "I can see cases where the requirements list might be large for a roadmap."
- **What a plan must write back to its roadmap is listed in the plan,** "so it doesn't ever get lost and is documented as a set", in the way the Retro is part of the plan. It is done when the final phase closes. `dr-ship` only checks it, and a missing update holds up shipping.
- **A roadmap has no review step of its own; each plan written from it is approved by itself.** It does have a status, and it starts as a draft. The user says when it is approved, and plans are written only from an approved roadmap.
- **Status lives in the roadmap's header, not in folders.** The user first leaned towards `draft/`, `in_progress/` and `completed/` folders like plans, then chose one place for the file because many documents link to a roadmap.
- **Roadmap files are dated with the day they were created,** so that the folder shows which is newest. The date never changes.
- **A project is a repository, and it can hold any number of roadmaps.** A plan does not need one.
- **Old PRDs are left as they are.** `dr-plan` still reads one when pointed at it.

**Output formats and research (`dr-research`)**

Decided on 2026-12-01 and 2026-12-02, after research into the "HTML instead of markdown" debate and a measured sample.

- **Plans stay markdown.** A plan is a working file that the model edits and re-reads all through a run. On a real shipped plan, 57% of the final file was written by the gate and shipping, not by planning.
- **Research is written as HTML pages,** read in a browser. The user's good experience with HTML was with research reports.
- **Diagrams in HTML are SVG, not Mermaid.**
- **The look is the prototype's:** light and dark mode from the system setting, breadcrumbs, previous/up/next links, a contents rail beside long pages, cards, and hand-drawn diagrams. The user approved it on 2026-12-02 and may want to iterate on the design before the skill is finished.
- **The brief is the user's own prompt for the dragons wiki:** research a topic thoroughly and organise it as a small site with index pages, tables of contents and navigation between pages and back to the index. The old skill's fixed report shape is what the user called outdated.
- **Research lives in `_project/research/` only.**
- **Research is sometimes added to later** ("sometimes we reprompt to go deeper"), so going deeper adds pages to the same folder.

## Drafted on my own judgment, not asked

- **`dr-research` design** (first draft 2026-12-02; the user agreed the outline of it and the details are mine. Six changes were made on 2026-12-03 after the first real run, each agreed by the user; they are marked below).
  - *One stop.* The skill shows an outline (questions, pages, what is left out, the folder), asks once, and then works to the end. It asks through the structured question tool so that the turn does not end, because a skill's pre-approved tools are cleared at the user's next message. Whether that holds is not tested.
  - *The model may invoke it* (confirmed by the user 2026-12-03: "I like the model starting the skill by itself"). I first proposed that only the user could start it. I changed it because a plain "go deeper on X" would otherwise not load the skill and the model would write pages freehand, which is the reason `dr-ship` stopped being explicit-only. The outline stop limits the cost of a misfire.
  - *A request only to research something is asked about first* (the user, 2026-12-03: "It should ask if you want to do formal research with the skill if that happens"). When the request has no word about keeping the result, the model asks whether the user wants formal research with the skill or an answer in the conversation. The instruction sits in the description, because the skill's body is not read until the skill loads. The outline question offers the same choice in case the skill was loaded anyway. The wording of both is mine.
  - *The shape follows the question.* One page for a narrow question, chapters in numbered folders for a broad topic. No fixed file set.
  - *Each research folder carries its own `style.css`,* so a folder can be moved or shared whole. The skill copies `assets/style.css` unchanged, by a shell copy or with the file tools. The first draft asked for the file tools only, to avoid a `cp` grant; in the first real run the model used a shell `cp` anyway and the copy was identical, so on 2026-12-03 the skill was changed to allow either. Through the file tools the copy costs about 3,100 tokens.
  - *A diagram always shows at its drawn size and scrolls sideways on a narrow screen* (changed 2026-12-03). The first draft shrank diagrams up to 560 wide to fit, which left a 540-wide diagram with 8px text on a phone. The `scroll` class is gone; a diagram is kept to 760 wide, the text column, and nothing may be drawn outside its viewBox. Two smaller additions of mine from the same run: `fill="none"` is named as a literal colour to avoid, and the final check looks for `fill` and `stroke` attributes.
  - *Tables on a phone* (fixed 2026-12-03). Code in a table cell no longer breaks mid-word, and under 34rem each column is at least 10rem wide, so a table with several columns scrolls sideways.
  - *A sub-agent's report is a summary, not the page* (added 2026-12-03). A claim the answer rests on has to be read directly or quoted exactly, and Gaps lists what was read only through summaries. The first run did this unprompted.
  - *The limit is on the project, not on all writing* (reworded 2026-12-03). Research changes nothing in the project outside its folder; downloaded working files go to scratch or a temporary folder. The first run saved downloads to the user's scratch folder, which the old wording forbade.
  - *The home page* takes a contents rail like any other page, and has a table of the claims the answer rests on when the research feeds a decision (both added to the page reference 2026-12-03).
  - *No shell in the pre-approved tools.* The first run made 57 shell calls (downloading pages, searching them, a local server for the browser check). It ran in auto permission mode, so whether those calls would prompt in other modes is not known. Left as it is; open.
  - *The frame is fixed and the body is free.* `references/pages.md` gives the page frame, the class list and the diagram rules. Other people's experience was that fixed page styling with a freeform body is what survives, and that template-led HTML skills fail.
  - *No scripts, nothing loaded from outside, images as links.* So there is no light/dark toggle button; the pages follow the system setting.
  - *The contents rail lists a page's own sections only,* never other pages, so adding a page touches the new page, its chapter overview, the home page and its two neighbours.
  - *Folder name `YYYY-MM-DD-short-name`,* as for plans. The date does not change when research is added to.
  - *Kept from the old skill:* the refusal to write research without web access, a link at each claim, measured against estimated numbers, a section on what is missing, and, for research that feeds a decision, a check of the few claims the answer rests on.
  - *Dropped from the old skill:* the Standard and Deep paths, the claim ledger, the fixed `index`/`findings`/`resources`/`recommendations` set, separate deep-dive folders, palette and width controls, repair mode, the corpus index page, versioned shared assets and the bundled scripts (3.9 MB).
  - *Left out of the first version:* writing chapters in parallel with sub-agents.
  - *Measured cost, from the prototype* (a stand-in tokenizer, and the pages were not word-for-word copies): text came to 1.5 to 1.7 times its markdown, each SVG to 388 to 1,085 tokens against 62 to 124 for the Mermaid or ASCII it replaced, and whole pages to 2.1 and 3 times.

- **`dr-roadmap` design** (first draft 2026-12-03; the decisions above are the user's, and everything here is mine).
  - *The sections.* Destination, Done when, Starting point, Out of scope, Constraints and decisions, Requirements, Milestones, Not yet specified, Open questions, Changes. Taken from the research: BMAD's initiative file, Matt Pocock's `wayfinder` (Not yet specified), and the user's own hand-written maps. No length target.
  - *What a requirement is.* One thing that must be true, with the design left to the plan. The skill gives the level and no limit on the count.
  - *The size guide.* A milestone is "usually the size of one plan ... a handful of phases; three to six is typical". The figure comes from the user's 127 completed plans written with the old template (median 4 phases, 83% between 3 and 6); no outside source sizes a unit at this level. "Three plans or more is usually two milestones" is mine as well.
  - *One stop.* The skill shows the proposed milestones, one line each, and asks once before writing the file, as `dr-research` does with its outline.
  - *It declines work that fits one plan,* and `dr-plan` says so when asked for work too big for one plan. Either still does the work if the user insists.
  - *The model may start it, including on a request for a PRD or a spec for work that will take several plans.* Not tested.
  - *The map records what is finished, not what is in flight.* Milestone status is `to do`, `part done`, `done` or `dropped`. `dr-plan` does not edit the roadmap when it writes a plan; whether a milestone is taken is found by searching plan headers for the roadmap's file name and reading the `Roadmap` field. This keeps every plan-driven edit to the roadmap in one place, the plan's "Roadmap update" section, and an abandoned draft plan leaves no stale mark. The cost is that the roadmap alone does not show a plan in progress; `/dr-roadmap` reports that when asked.
  - *Links.* A plan names its roadmap by path and milestone in a `Roadmap` header field (`..., M3` or `..., M4 part B`). The roadmap names a finished plan by its short name, because plan files move and are renamed.
  - *The write-back is made whether or not the plan is staying open,* with a note of what is outstanding, because the Retro is written at the same point without condition and the roadmap only changes on the default branch when the pull request is merged. It adds notes and never rewrites; it changes nothing else in the roadmap.
  - *Shipping with the update missing.* `dr-ship` checks that each line is ticked and that the map bears the ticks out. "Finish first" makes the update through `dr-gate` with no follow-up phase and a commit of its own, `Roadmap update (plan [short-name])`. "Ship anyway" leaves the roadmap out of date and says so. Open point for the user: whether `dr-ship` should make the update itself in that case, as it drafts an empty Retro.
  - *Who changes what.* Finished milestones are records. Open ones can be re-cut through `dr-roadmap`, shown first and recorded under Changes. A planner that finds a milestone the wrong size stops and says so. M and R numbers are never reused.
  - *Picking the next milestone.* The first in the map's order that is `to do` or `part done`, whose dependencies are `done`, that no plan has, and that no blocking question holds. A hand milestone that is next in line stops the planner with a message.
  - *Learnings.* `dr-plan` still reads the three most recent completed plans, and for a milestone also reads the three most recent completed plans from the same roadmap.
  - *`dr-plan` may approve a roadmap* (set `draft` to `in_progress`) when the user confirms, so that a request to plan from a draft does not need a second command.
  - *The pull request description names the milestone and the roadmap,* in one line.
  - *The `AGENTS.md` block gained five roadmap rules.* Existing projects need `/dr-init` again to get them and the new folder.
  - *Known limit.* Two plans from one roadmap carried out at the same time both edit the roadmap file and can conflict when merged. A plan written on one branch is not visible to a planner on another, so the same milestone could be planned twice.
  - *Dropped from the old skill:* the fixed questions, the feature types and the AI overlay, the 14-section template (user stories, functional and non-functional requirements, acceptance criteria, release strategy and the rest), status and version fields with a refinement history, backups and diff summaries on every change. Kept in substance: goals, non-goals, open questions, and decisions with dates.

- **Built-in `/code-review` is called with no arguments.** The smoke test showed the model cannot tell its session's effort level, so "inherit" cannot be passed explicitly; with no level the built-in uses the level the user last chose. Its default scope on a plan branch is the whole plan.
- **`dr-init` design.** One managed block between two marker comments, copied exactly from `references/agents-block.md`; "up to date" means the block matches that file, with no version numbers. The block adds the gate, follow-up-phase and ship rules, which stay in context for the whole session.
- **`/dr-ship` design.** Kept from the old skill: read-only preflight, a fixed report shape, the `main` guard, no merge or force-push, multi-line text passed through files, and display fallback when a pull request cannot be created. New or changed, and not agreed point by point, though all of it ran on two real ships without objection:
  - Phase commits already exist, so shipping normally commits nothing; only close-out edits to the plan file get a commit. Uncommitted changes are shown and never swept in.
  - What holds up shipping: an unclosed phase, a review that could not run, an unticked success criterion, an open blocking question, a failing Definition of Done. Overruled findings and "Not verified" items are shown for information only.
  - "Ship anyway" writes a dated `## Shipped with open items` section into the plan instead of tagging checkboxes.
  - The Definition of Done is run once more before the report. The old `--verify` flag is gone, because the final phase is always reviewed.
  - `/dr-ship summary` writes the pull request description and commit message without shipping.
  - The closing report's line about the squash default depends on the number of commits on the branch (added 2026-12-01). With more than one, GitHub's default title is the pull request's title; with exactly one, it is that commit's subject, so the user is told to paste the Title. A single-phase plan closed by the gate produces one commit. The one-commit behaviour is taken from the definition of GitHub's `COMMIT_OR_PR_TITLE` setting and has not been seen; check it on the next single-phase pull request.
  - A plugin installed from a local marketplace path is read in place (`claude plugin list` shows "Read from" the source folder), so edits reach the installed copy in a new session without a version change.
- **The built-in `/code-review` is not repeated for a follow-up phase** unless the change is substantial. The two agents still review it.
- **Finding lines carry a severity word** (`[failed criterion]`, `[blocking]`, `[should fix]`, `[note]`) and a deferred finding is marked `; resolved in Phase N` when dealt with, so the ship report can tell what is open.
- **The short name identifies a plan, not the date.** Because the date in the file name changes on completion, branches are `plan-[short-name]` and commits end in `(plan [short-name])`. `dr-plan` therefore requires the short name to be unique across `draft/`, `in_progress/` and `completed/`. The rename happens where the plan moves to `completed/`: in `dr-gate` part 7, or in `dr-ship` close-out if the plan is still in `in_progress/`. A plan brought back for a follow-up phase keeps its name and is re-dated when it completes again. Not yet tested; the smoke-test fixtures and checkers still use numbered plans.
- **How the 2026-11-30 autonomy decision is written** (my wording, not yet tested). Mid-plan stops in `dr-gate`: the skill or reviewers unavailable after one retry, a check believed wrong, findings unresolved after two review rounds, an open Blocking question, or work the plan does not cover. User-only criteria and findings deferred to the user are recorded as waiting and asked together after the last review. `dr-plan` now prefers a check the model can run over a user-only criterion, marks any that remain `(needs the user)` and names them in its finish report. The `dr-init` block gained one line telling the model to run an approved plan through to its last phase. That line first said to stop for "a check that is the user's to make", which contradicted `dr-gate`; it was reworded on 2026-12-01 to say such checks are noted and asked together after the last phase. Existing projects need `/dr-init` again to refresh the block.
- **How the phase-commit bodies are written** (my wording, not yet tested). Body lines start with `- `, not `* `, because GitHub's default squash message already puts `* ` in front of each commit's subject line; the phase subjects then read as headings over their lists. At most eight lines per phase, about the code and its behaviour, not the plan file, checks or review. `dr-gate` passes the message through `.dr-gate-commit.tmp` and `git commit -F`. After shipping, `dr-ship` says the squash default is the pull request title plus the phase lists, and flags any commit with no body. To check on the next pull request: how GitHub lays out the bodies under each subject line.
- **Pre-approved commands** (agreed in outline 2026-12-01; the details are mine, and none of it is tested). `dr-gate` now lists the git commands it runs in `allowed-tools`, as `dr-ship` did, and both skills list each one for the PowerShell tool as well as Bash, because the real runs on Windows went through PowerShell. From the Claude Code documentation, read on 2026-12-01:
  - `allowed-tools` pre-approves and does not restrict. The grant lasts for the turn that invoked the skill and clears at the user's next message, so it covers a plan that runs in one turn.
  - `PowerShell(...)` rules take the same shape as `Bash(...)` rules. In a compound command every part must be allowed, so the skills say to run one command per call.
  - Invoking a skill that sets `allowed-tools` can itself prompt (seen on 2026-12-03; see the permission test in the testing notes). `dr-gate` lists `Skill(factory:dr-gate)` and `Skill(code-review)` for later invocations in the same turn; the first invocation is not covered. The plugin-qualified name form is not shown in the documentation.
  - My narrowing: `dr-gate` allows only `git switch -c` and `git branch --show-current`, not every form of those commands, and both skills allow `rm` only on their own temporary file (`dr-ship` used to allow any `rm`). `dr-ship` keeps its broader `git switch` and `git branch` entries.
  - Not covered: a plan's own Definition of Done commands. The README tells the user to allow those in the project's settings or permission mode. A later option is for `dr-init` to offer to write those allow rules.
- **Marketplace name `factory`.** The plugin installs as `factory@factory`. The plugin id itself has to be lowercase, so "Factory" appears as the display name in the README and the descriptions.

## Left out for now

- Language guideline skills. The reviewer loads them if present and reports which it used. The old `react-19` skill and `mvp/references/conventions/elixir*.md` are starting material.
- Codex agent definitions (`.codex/agents/*.toml`). Codex plugins cannot carry agents, so these need an installer step or generation from the Claude files. Decide then whether the Claude files are the source or both come from a neutral file.
- Hooks, evals and fixtures.

## To verify before relying on it

- `dr-roadmap` on real work. Nothing has been written with it past the question that follows the proposed milestones, because a headless run ends there. Untested: the roadmap file itself and whether its sections come out at the right level; changing a roadmap, re-cutting milestones and the Changes list; approval; marking a hand milestone done; the status report; whether the model starts the skill by itself and on a request for a PRD; a milestone with two parts through to `done`; a roadmap reaching `completed`; and the roadmap update on a plan that stays open or gets a follow-up phase.
- `dr-ship` after its question about a missing roadmap update: "Finish first" through `dr-gate`, with its own commit, and "Ship anyway". The report row and the question were seen once. Also a real ship, with a remote, of a plan that came from a roadmap.
- `dr-init` with the seventh folder and the new rules in the block.
- `dr-research` where the first run could not show it. That run was started by typing `/factory:dr-research` in auto permission mode. Still unknown: whether asking through the question tool keeps the pre-approved tools for the rest of the run; whether the pre-approved web tools run without prompts in the default mode once the skill is loaded, and what the shell calls do there; whether the description fires reliably (the tests below ran each prompt once); what happens after the user answers the formal-research question, and the fourth choice in the outline question; and going deeper by adding pages, with the navigation changes that needs. The one follow-up so far edited five existing pages and added none.
- The changes of 2026-12-03 in a real run. The stylesheet changes were looked at in a browser against a copy of the first run's pages (phone and desktop width). The changed wording in the skill and the page reference has not been run.
- The research pages at tablet width, and in print.
- SVG diagrams of the harder kinds. The prototype redrew a flow of 10 boxes and 14 arrows, a scale and a layout drawing. Class, sequence and Gantt diagrams have not been tried by hand.
- Whether the gate survives a long session. Across three smoke-test runs the model reloaded `dr-gate` for each phase once (run 3) and otherwise invoked it once and closed later phases from the instructions already in context. The gate was applied in full every time. Accepted for now; check on a real plan long enough for the context to be compacted.
- Whether the reviewer model rule holds on an Opus or Fable session. On Sonnet the model passed `sonnet` correctly; it could not tell its effort level.
- Whether the pre-approved commands in `dr-gate` and `dr-ship` stop permission prompts on a real run, under both shell tools, and whether the grant survives the pause while background reviewers run.
- Whether Codex gives a spawned agent a fresh context by default; the docs do not say.
- Whether the built-in `/code-review` reads `AGENTS.md` (documented only for `CLAUDE.md`), whether it runs tests or builds (it starts alongside the verifier, which does), and which model it uses.
- Whether a blocking hook can enforce the gate. No hook event marks a phase boundary.
- Whether `claude plugin eval` suits testing the two agents with repeated runs.
- The reviewers against the old verifier fixtures, which first need porting to the new plan shape.

## Testing notes

- **First real run, 2026-11-30** (`ai-practice-app`, React conversion, two phases, Fable session). Both phases closed with both reviewers, the built-in review ran at the final phase, branch and commit names followed the short-name rule, and the pull request was created through `gh`. Three things went wrong:
  - The plugin dropped out of the session mid-run (`Unknown skill: factory:dr-gate`, and a later `/reload-plugins` reported 0 plugins). The model stopped as the plan's gate note says. Cause not established; the last command before it was `/reload-skills` run straight after `/reload-plugins`.
  - The planner wrote a success criterion that only the user could confirm, so the final gate waited about ten minutes on a question.
  - `dr-ship` asked "Ship it?" after an explicit `/dr-ship`.
- **Second real run, 2026-11-30** (`ai-practice-app`, plan `react-router-skills-page`, two phases). It shipped as pull request #2, with the "Left out" row and the Title and Body output as written. Its session log has not been read for stops. GitHub's default squash message was only the two phase subject lines, which led to the phase-commit bodies.
- **Both real runs issued most git commands through the PowerShell tool,** not Bash (Windows, PowerShell as the primary shell). `Bash(...)` entries in a skill's `allowed-tools` do not cover those calls.
- The expected-result files in `smoke-logs/` (`ship-expected.md` and the checkers) and the `init-tests` checker describe earlier behaviour: numbered plans, a question on the clean ship path, and a `.gitkeep` only in folders that `dr-init` creates.
- **Cold-read test of `dr-research`'s page reference, 2026-12-02.** A fresh agent was given only `references/pages.md`, the stylesheet and one markdown page from the dragons wiki, and wrote the page as HTML without a browser. Rendered afterwards, the page matched the prototype's design, and its state diagram (10 states, 17 transitions) had no overlaps or crossed labels. The agent listed where the reference was silent; those gaps were then filled (kicker, a previous link equal to up, pages without sources, text widths, two-line boxes, bent and two-way arrows, arrow labels, start dots, the scroll rule). The filled-in reference was first used in the real run of 2026-12-03.
- **First real run of `dr-research`, 2026-12-03.** The user ran it in a real project on a three-part question (an image API, a choice of browser library, and where to do image transforms). It wrote 14 pages in three chapters with four diagrams, in about 18 minutes after the outline was approved, and a follow-up in the same session updated five pages and added a Changes entry. Checked afterwards from the pages and the session log:
  - *Held:* every link and anchor resolved; the frame order was right on every page; no scripts, inline styles or invented classes; the stylesheet copy was identical; all four diagrams were clean in light and dark mode; the outline was shown as text and asked once through the question tool; the skill opened its pages in a browser before finishing, and separately removed `fill="none"` attributes from two diagrams; an outline statement that came from a search summary was corrected in the research and the correction recorded.
  - *Sources:* of 53 cited links, 47 were fetched in the session at the cited address and three were links to images. The other three were cited at an address that was not itself fetched. For two (the Vix and Image repositories) the same project's documentation was fetched at another address; Vix's README is the single source for one claim in the research's own claims table. For one (a page of the `openai_ex` documentation) only neighbouring pages were fetched. Whether each cited passage says what the research claims was not checked.
  - *Found:* at phone width, table columns were squeezed and code broke mid-word, and diagrams shrank until their text was about 8px. The stylesheet was copied by shell, not with the file tools. Downloads went to the user's scratch folder. The page reference did not say whether the home page takes a contents rail and left out the claims table. These led to the changes of 2026-12-03 listed under the `dr-research` design.
  - *Not shown by this run:* anything about permission prompts (auto mode), the model starting the skill by itself, or going deeper with new pages.
- **Trigger test of `dr-research`, 2026-12-03.** Four prompts were each run once in a fresh headless session (Opus 5.5) in a throwaway project holding one small research folder, cut off after three turns. A request to go deeper on that folder, in plain words, made the model call for the skill. So did a request for new research to be "written up so I can keep it in the project". An ordinary question (the difference between two SQL joins) and a request to look up a version number did not; the second was answered with a web search in the conversation. The sessions also listed a general `deep-research` skill from elsewhere, and the model chose `dr-research` for both requests. One run of each prompt shows the description can work, not how often it does. A bare "research X" with no word about keeping it was tried later the same day; see below.
  - *Loading was refused in this test.* Both calls were refused, because a headless session cannot be asked: "Execute skill: factory:dr-research. The user can add the allow rule Skill(factory:dr-research) to .claude/settings.local.json to let it run without asking." In an interactive session that is a permission prompt before the skill loads. A typed `/dr-research` does not go through it. So the skill's text was never loaded in this test; it shows the model's choice and nothing after it. The permission test below shows what brings the prompt.
- **Permission test, 2026-12-03.** The Claude Code documentation, read that day, does not say what makes it ask before the model loads a skill, so it was tried. Each case was run once, headless.
  - *Default mode, a skill with no `allowed-tools`:* loaded without asking.
  - *Default mode, a second skill of the same shape with `allowed-tools: Read`:* refused, with the same message as above.
  - *Auto mode, `dr-research` asked for in plain words:* loaded without asking.
  - So the prompt comes with a skill that pre-approves tools, in the default mode. All five Factory skills set `allowed-tools`. Not seen: the interactive prompt itself, whether it offers to remember the answer, and the other permission modes.
  - In another run in the default mode, with the skill not loaded, two direct page fetches were refused for want of permission, while a web search ran and a fetch through a sub-agent returned a report. That is what the skill's pre-approval of the web tools is for; whether it works once the skill is loaded is still not tested.
- **Bare research requests, 2026-12-03.** Three requests only to research something, with no word about keeping the result, were each run once before and once after the description gained its ask-first sentence (headless, default mode, Opus 5.5). Before: two called for `dr-research` straight away and one started fetching pages; none asked. After: all three asked whether the user wanted a formal write-up or an answer in the conversation, and made no tool calls. The four prompts of the first trigger test, run again, behaved as before. Every session listed the general `deep-research` skill and no run chose it. A headless run ends at the question, so what follows the user's answer is not tested.
- **First tests of the roadmap changes, 2026-12-03.** A throwaway project (a small notes tool with one test) was given a roadmap with status `in_progress` holding four milestones: M1 done by an earlier plan, M2 in two parts, M3 by hand, M4 waiting on both. It also held that earlier plan in `completed/` and a second roadmap with status `draft`. Each prompt below was typed as a command and run once, headless, on Opus 5.5, in its own copy of the project.
  - *`/factory:dr-plan next milestone of the notes search roadmap`.* It took M2 part A and said why, wrote a one-phase plan to `draft/`, filled the `Roadmap` field as `` `_project/roadmaps/2026-11-20-notes-search.md`, M2 part A ``, and wrote the "Roadmap update" section with `part done, because part B remains` and a note for part B. It carried the roadmap's constraint (standard library only) and the earlier plan's note about ids into the plan, applied that plan's Learning, named the requirement in the success criteria, raised one blocking question the roadmap had left open, and left the roadmap file untouched.
  - *`/factory:dr-plan` pointed at the draft roadmap.* It wrote no plan, said the roadmap was a draft, and offered to approve it and then plan its first milestone.
  - *`/factory:dr-roadmap` with a large request* (accounts, a server, sharing, comments, an activity feed). It read the code, proposed six milestones in a table with dependencies and plan counts, put a spike first, listed what it would leave out of scope and unspecified, and asked whether to go ahead, adjust or cancel. It wrote no file. Unasked, it pointed out that the request contradicted two constraints of the roadmap already in progress and said that roadmap would need changing.
  - *`/factory:dr-roadmap` with a one-function request.* It said the work fits one plan, wrote nothing, and pointed to `/dr-plan`.
  - *The plan from the first run, carried out.* I answered its blocking question by hand, moved it to `in_progress/` and ran "The plan in `_project/plans/in_progress/` is approved. Carry it out." headless, with file edits accepted and `node` and `git` allowed. It built the phase, closed it through `dr-gate` with both reviewers and the built-in review, and made the roadmap update: the map row became `A: word-search-scan (done 2026-12-03), B` with status `part done`, two notes starting `(word-search-scan)` were added to M2 for part B, the `Updated` date changed, and nothing else in the roadmap did. All three lines under "Roadmap update" were ticked with what was written, the third as "Does not apply: M2, M3 and M4 remain". The roadmap file, the plan's move to `completed/` and the code went into the one phase commit. About five and a half minutes.
  - *`/factory:dr-ship` on that result* (no remote). The report showed `✅ Roadmap update  done, M2 (part A) of notes-search`, nothing was asked, and the closing report had `Roadmap: M2 of notes-search, part done; next is M2 part B`. The pull request description named the milestone and the roadmap's path.
  - *`/factory:dr-ship` with the update undone.* In a copy, the roadmap was put back and the three lines unticked. The report showed `⚠️ Roadmap update  NOT DONE: 3 lines`, quoted the lines, said the map still read `A, B` and `to do`, and asked: ship anyway, finish first, adjust or abort. Nothing was changed. The run ends at the question.
  - *`/factory:dr-plan next milestone` after part A.* It took M2 part B, then wrote no plan. It timed the existing search, found that the plain scan already met the one-second requirement except for long notes, saw that a saved index would conflict with the roadmap's one-file constraint, and stopped with two ways to change the roadmap through `/dr-roadmap`. This is the "wrong size or shape" stop, not arranged by the fixture. It saved its timing scripts in the user's scratch folder.
  - *`/factory:dr-roadmap where does the notes search roadmap stand?`* It reported each milestone in a table (done and by which plan, part done, ready but by hand, waiting), named part B as next, changed nothing, and added that the finished plan's commit was not yet merged.
  - In three of the runs the model first tried to read a skill's template with a shell `cat` or `tail` together with project files, which Claude Code blocked, and then read it with the Read tool.
  - *`/factory:dr-plan` with a small request that belongs to no roadmap,* in the project with a roadmap in progress. It wrote an ordinary plan with `Roadmap: none` and no "Roadmap update" section, and did not attach the work to a milestone.
  - One run of each, on a toy project. The ten runs cost about $6.80 in all. The fixture, scripts and event streams are outside this repository.
- Agent definitions load once per session. Start a fresh session after editing an agent file.
- A test project's `AGENTS.md` still carries the old Task Completion Protocol, which tells the model to tick task checkboxes. It conflicts with the new plan shape and needs replacing in that project.
- The old `project-management:plan-verifier` expects Tasks and Verification blocks. Do not point it at a new-shape plan.
