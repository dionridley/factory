# Working notes

Draft successor to the `project-management` bundle in `dionridley/ai-tools` (cloned beside this folder as `ai-tools/`, read-only reference). Started 2026-11-27. All four skills and both agents were smoke-tested on throwaway projects, and two plans have been run and shipped on a real project (see "Testing notes"). The smoke-test fixtures and logs live outside this repository and describe earlier behaviour.

## What is in this draft

| File | What it is |
|---|---|
| `skills/dr-plan/` | Create, revise and answer questions in a plan. Replaces the old CREATE, REFINE and QUESTION RESOLUTION modes. |
| `skills/dr-gate/` | Closes a phase: Definition of Done, independent review, written Result, commit. New. |
| `skills/dr-init/` | Creates the `_project/` folders and writes one managed block into `AGENTS.md`; replaces the older plugin's sections when it finds them. |
| `skills/dr-ship/` | Readiness check, ship report, close-out, push and pull request; asks only when something holds up shipping. Replaces the old `dr-ship` and `dr-plan`'s SUMMARY mode. |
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

- **`dr-init` creates `_project/plans/` (draft, in_progress, completed), `_project/docs/` and `_project/resources/`.** `prd/` and `research/` wait until those skills are revisited; existing ones are left alone.
- **If a root `CLAUDE.md` exists, `dr-init` offers to add an `@AGENTS.md` line to it** and nothing more. The old move-and-delete behaviour is gone.
- **All five folders always hold a `.gitkeep`** (decided 2026-12-01). `dr-init` adds the file to any of the five that lacks one, including a folder that already exists and holds files, so that a folder which empties out later stays in git. Not yet tested; the `init-tests` checker expects the earlier behaviour.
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

## Drafted on my own judgment, not asked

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
  - Invoking a skill that sets `allowed-tools` can itself prompt. `dr-gate` lists `Skill(factory:dr-gate)` and `Skill(code-review)` for later invocations in the same turn; the first invocation is not covered. The plugin-qualified name form is not shown in the documentation.
  - My narrowing: `dr-gate` allows only `git switch -c` and `git branch --show-current`, not every form of those commands, and both skills allow `rm` only on their own temporary file (`dr-ship` used to allow any `rm`). `dr-ship` keeps its broader `git switch` and `git branch` entries.
  - Not covered: a plan's own Definition of Done commands. The README tells the user to allow those in the project's settings or permission mode. A later option is for `dr-init` to offer to write those allow rules.
- **Marketplace name `factory`.** The plugin installs as `factory@factory`. The plugin id itself has to be lowercase, so "Factory" appears as the display name in the README and the descriptions.

## Left out for now

- Language guideline skills. The reviewer loads them if present and reports which it used. The old `react-19` skill and `mvp/references/conventions/elixir*.md` are starting material.
- Codex agent definitions (`.codex/agents/*.toml`). Codex plugins cannot carry agents, so these need an installer step or generation from the Claude files. Decide then whether the Claude files are the source or both come from a neutral file.
- Hooks, evals and fixtures.

## To verify before relying on it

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
- Agent definitions load once per session. Start a fresh session after editing an agent file.
- A test project's `AGENTS.md` still carries the old Task Completion Protocol, which tells the model to tick task checkboxes. It conflicts with the new plan shape and needs replacing in that project.
- The old `project-management:plan-verifier` expects Tasks and Verification blocks. Do not point it at a new-shape plan.
