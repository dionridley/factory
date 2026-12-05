---
name: dr-ship
description: Ship a finished implementation plan. Checks the plan is ready, shows a ship report, then closes out the plan, pushes the branch and opens or updates a pull request with a description written from the plan. It asks before acting only when the report shows a problem. Use whenever the user asks to ship, publish or open a pull request for a plan, in any wording (for example /dr-ship, or "ship this"), instead of pushing by hand. Never use it on your own initiative.
argument-hint: "[plan path] [summary]"
allowed-tools:
  - Read
  - Write
  - Edit
  - Glob
  - Grep
  - AskUserQuestion
  - Bash(git status *)
  - Bash(git log *)
  - Bash(git add *)
  - Bash(git commit *)
  - Bash(git push *)
  - Bash(git mv *)
  - Bash(git switch *)
  - Bash(git branch *)
  - Bash(git remote *)
  - Bash(git rev-parse *)
  - Bash(git check-ignore *)
  - Bash(gh auth status *)
  - Bash(gh pr view *)
  - Bash(gh pr create *)
  - Bash(gh pr edit *)
  - Bash(rm .dr-ship-pr-body.tmp)
  - PowerShell(git status *)
  - PowerShell(git log *)
  - PowerShell(git add *)
  - PowerShell(git commit *)
  - PowerShell(git push *)
  - PowerShell(git mv *)
  - PowerShell(git switch *)
  - PowerShell(git branch *)
  - PowerShell(git remote *)
  - PowerShell(git rev-parse *)
  - PowerShell(git check-ignore *)
  - PowerShell(gh auth status *)
  - PowerShell(gh pr view *)
  - PowerShell(gh pr create *)
  - PowerShell(gh pr edit *)
  - PowerShell(rm .dr-ship-pr-body.tmp)
---

# Ship a finished plan

Shipping publishes work: it pushes a branch and opens a pull request that other people will see. Use this skill whenever the user asks for that, however they word it, so that every ship goes through the same checks and the same report. Do not ship because a plan has just finished or because it seems like the next step; if the user has not asked, stop and ask.

By the time a plan is shipped, its phases are already committed, one commit per phase, by the `dr-gate` skill. So shipping is mostly a check and a push. It works in this order: find the plan, look without touching anything, show one report, then act. The user's request to ship is the approval. Ask again only when the report shows something that holds up shipping.

If the arguments include the word `summary`, do not ship. Write the pull request description and the commit message described in `references/summary.md`, show them, and stop.

## 1. Find the plan

Use the plan the user named. Otherwise look at the commits on the current branch that are not on the default branch; phase commits end in `(plan [short-name])`, and the plan is the file in `_project/plans/in_progress/` or `_project/plans/completed/` named `YYYY-MM-DD-[short-name].md`. The short name identifies the plan; the date in front of it changes when the plan is completed, so do not match on it. Failing that, use the only plan in `in_progress/`. If it is still unclear, ask.

## 2. Look, without changing anything

Nothing in this part edits a file, makes a commit or contacts the remote. If shipping stops at the report, the repository is exactly as you found it.

**Read the plan for readiness.** Ignore anything inside a fenced code block; plans quote examples.

These hold up shipping until the user finishes them or chooses to ship anyway:

- A phase with no Result, or a Result with no dated `Closed` line.
- A Result whose `Review` reads `could not run`, unless it says the user approved continuing.
- A finding of any severity that was deferred and is not marked resolved. Deferred means it is real and not yet dealt with, so the user decides whether to ship without it.
- A success criterion that is not ticked.
- A question still listed under Blocking.
- A Definition of Done command that fails now.
- A roadmap update that is not done. This applies to every plan whose `Roadmap` field names a roadmap. The plan must have a "Roadmap update" section, each line in it must be ticked, and the roadmap must bear the ticks out: open the roadmap the field names and confirm that the milestone's row in the map records this plan as done. A missing section, an unticked line, and a tick with no matching edit all count as not done. This one has its own question in part 3, because shipping can make the update itself.

These are shown to the user and do not hold up shipping:

- A `[failed criterion]` or `[blocking]` finding that was rejected. The executing model is allowed to overrule a reviewer; the user should see where it did.
- Items under "Not verified".
- An empty Retro. It is drafted during close-out.

Tell where the plan stands from the folder it is in, not from its `Status` line.

**Run the Definition of Done once more.** The user is about to publish this state of the code, so confirm it passes now.

**Read the git state.** The current branch; the commits that a push would send (`git log` against the upstream, or against the default branch if there is no upstream); uncommitted changes; whether there is a remote and an upstream; and, for a GitHub remote, whether `gh` is signed in and whether the branch already has a pull request.

**If the current branch is `main` or `master`,** stop and ask before going further: create a branch for this plan (recommended), ship from this branch anyway, or abort.

## 3. Show the ship report, and ask only if something holds it up

Print the report as ordinary output, in exactly this shape, so that it reads the same every time. Keep every row, in this order.

```
SHIP REPORT: [plan name] (plan [short-name])

READINESS
  [mark] Phases closed        [n] of [total]
  [mark] Definition of Done   passing | FAILING: [command]
  [mark] Reviews              [n] ran, [n] not required, [n] could not run
  [mark] Open findings        [n] deferred, [n] of them failed or blocking
  [mark] Overruled            [n] failed or blocking findings rejected
  [mark] Not verified         [n] items
  [mark] Success criteria     [n] of [total]
  [mark] Blocking questions   none | [n]
  [mark] Retro                written | will draft
  [mark] Roadmap update       done, [milestone] of [roadmap short name] | NOT DONE: [n] lines | NOT DONE: no section in the plan | no roadmap

SHIP PLAN
  Branch      [branch]
  Commits     [n] to push
  Close-out   [what will change in the plan file and its roadmap, or "nothing to do"]
  Push        origin/[branch], new upstream | origin/[branch] | no remote, nothing pushed
  PR          create | update #[N], replaces its description | display only ([reason])

COMMITS ([n])
  [short sha] [subject]

NOT INCLUDED ([n] uncommitted)
  [status] [path]
```

- **Marks:** `✅` for fine, `⚠️` for something that holds up shipping, `ℹ️` for something shown for information.
- **Lists:** show at most ten commits and ten uncommitted paths, then `(+[k] more)`. Leave out the NOT INCLUDED block when there is nothing uncommitted.
- **After the report,** if anything holds up shipping, list those items in a few lines, quoting each from the plan.

Uncommitted changes are never swept into a commit. Each phase commit already holds that phase's work, so anything uncommitted now is either unrelated or unfinished, and the user decides about it.

**When nothing holds up shipping, do not ask.** The user asked to ship and the report shows nothing against it, so a question here would only confirm the same request a second time. Say in one line that you are shipping, and go on to part 4. Uncommitted changes do not hold up shipping; the report lists them and the closing report repeats them.

If the user's request carried an adjustment (skip the push, leave the pull request alone, include a named uncommitted file), apply it and show it in the report's SHIP PLAN rows.

**When something other than the roadmap update holds up shipping, ask one short question,** with a structured question tool if one is available and in plain text if not. All the detail is in the report; do not repeat it in the question. Offer: Ship anyway, Finish first, Adjust, or Abort.

"Adjust" means the user changes something (include a named uncommitted file, skip the push, leave the pull request alone); apply it, print the report again and ask again. "Finish first" and "Abort" both stop here with nothing changed. For "Finish first", list what is left to do. Any work that follows goes into the plan as a follow-up phase, so load the `dr-gate` skill before changing anything; it explains how.

**When the roadmap update is not done, offer to make it now.** The roadmap is the record of what is left to build. A milestone it still shows as open will be planned and built a second time, so the update is not something to ship around. Ask about it in a question of its own, with these choices in this order:

- **Update the roadmap now (recommended).** Shipping makes the update in part 4 and carries on.
- **Stop.** Nothing is changed.
- **Ship without updating (not recommended).** Say in the choice itself what it costs: the roadmap will go on showing this milestone as not done, and the next plan written from it is likely to do the same work again.

Some rules for that question:

- **It stands apart from the other one.** If the roadmap update is the only thing holding up shipping, it is the only question. If other things hold it up too, ask both in one call. "Ship anyway" never covers the roadmap; only the third choice above leaves it out of date. A stop on either question ("Finish first", "Abort" or "Stop") stops everything with nothing changed, and the update is made only if shipping goes on.
- **A request that already answers it is not asked again.** If the user said to make the roadmap update when they asked to ship, show it in the report's Close-out row and make it. A request to ship without the update is not taken that way: ask, so that the user sees what it costs.
- **If the update cannot be made here,** because the roadmap file is not at the path the plan gives or its map has no such milestone, say so, do not guess at another file, and offer only the other two choices.

Nothing in part 4 needs a further approval. Do not ask again.

## 4. Ship

**Close out the plan.** Make every plan edit now, so it travels in one commit.

- If the roadmap update is to be made, make it first, as "The roadmap update" below describes.
- If the user chose "Ship anyway", or chose to ship without updating the roadmap, add a section named `## Shipped with open items` above the Retro, with today's date and one line for each item that was holding up shipping, quoted from the plan. If the user gave reasons, record them. A roadmap left without its update is one of those lines: `Roadmap update not made: [roadmap path] still shows [milestone] as not done`.
- If the Retro is empty, draft it from the phase Results: what worked, what didn't, and what a future plan should do differently. Do not invent details the plan does not support.
- If the plan is still in `in_progress/`, move it to `_project/plans/completed/` with `git mv` and set its `Status` to completed. Change the date at the start of its file name to today's in the same `git mv` (`YYYY-MM-DD-[short-name].md`, with the short name unchanged). A plan that is already in `completed/` keeps the name it has.
- Commit only the plan file, and the roadmap file if the update changed it, in one commit, with the message `Close out (plan [short-name])`. It is one line, so pass it with `-m`. `git mv` has already staged the move, so stage the plan at its new path, the roadmap if it changed, and nothing else; the plan's old path no longer exists. If nothing changed, make no commit. If git ignores the plan file, edit and move it on disk and make no commit.

### The roadmap update

This is the update that `dr-gate` makes when a plan's final phase closes. It is made here only when it was missed and the user chose to make it now. Write it the way `dr-gate` does, because the check in part 2 and the next planner both read it.

- **If the plan has no "Roadmap update" section, write one first,** just above the Retro. Start it with the roadmap's path and the milestone, then these lines, each as an unticked box: record this plan in the map against its milestone or part; add to the Notes of later milestones what they need to know from this work; set the roadmap's `Status` to `completed` if every milestone is now `done` or `dropped`.
- **Make each edit the section lists, in the roadmap file, and tick its line** with a few words on what you wrote. A line whose condition does not hold, such as completing the roadmap while milestones remain, is ticked and marked `does not apply`, with the reason.
- **Record the plan in the milestone's Plans cell** as `[short-name] (done YYYY-MM-DD)`, or `B: [short-name] (done YYYY-MM-DD)` for one part of a milestone, leaving the other parts as they are. The date is the day the plan's last phase closed. Set the milestone's status to `done`, or to `part done` while a part remains.
- **Take the notes from the plan:** its Results, its Decided list and its Retro. Write what a later milestone's planner needs and would not find out quickly from the code, and do not invent anything the plan does not support. Add notes; never rewrite one. Start each with the plan's short name, for example `(sync-engine) the sync endpoint returns 202 and finishes in the background`. If there is nothing to pass on, say so on the plan's line.
- **If the plan is shipping with other items open,** also add a line to this milestone's own Notes naming them, so that the roadmap does not claim more than the plan does.
- **Change nothing else in the roadmap,** and update its `Updated` date.

**Write the pull request description, its title and the combined commit message** as described in `references/summary.md`.

**Push.** Use `git push`, or `git push -u origin [branch]` when there is no upstream. With no remote, skip this and say so. If the push fails, show the error, skip the pull request, and still show the title and description so they are not lost.

**Open or update the pull request.**

- With a GitHub remote and `gh` signed in, create the pull request, or update the existing open one as the report said. Write the description to `.dr-ship-pr-body.tmp`, pass it with `--body-file`, and delete the file afterwards with `rm .dr-ship-pr-body.tmp`. The pull request's title is the title from `references/summary.md`.
- With a GitHub remote and no working `gh`, show the description and the compare link, `https://github.com/[owner]/[repo]/compare/[branch]?expand=1`.
- With any other remote, or a pull request that is already merged or closed, show the description for the user to paste.
- If a `gh` command fails, show the error and fall back to showing the description. The push has already succeeded; do not undo anything.

**Report what happened,** in this shape:

```
PLAN SHIPPED

Plan:    [name], now at _project/plans/completed/[file]
Branch:  [branch], [pushed to origin | not pushed: reason]
PR:      [created URL | updated URL | not created: reason]
Roadmap: [milestone] of [roadmap short name], [done | part done]; next is [milestone | nothing, the roadmap is completed] | OUT OF DATE: update not made | none
Open:    [n] items shipped open | none
Left out: [n] uncommitted files, not in the pull request | nothing

LEFT OUT ([n] uncommitted)
  [status] [path]
```

If the roadmap was left out of date, say so again in a line straight after the report, with what it will cost and how to put it right: running `/dr-ship` again on this branch offers the update once more, and makes it in a commit of its own.

Under LEFT OUT, name every uncommitted file, as the ship report's NOT INCLUDED block did: at most ten paths, then `(+[k] more)`. The user reads this report last and should not have to scroll back to learn which files stayed behind. Leave the block out when nothing is uncommitted.

Then say what the squash merge will use by default, in one or two lines. It depends on how many commits the pull request holds. Count every commit on the branch that is not on the default branch, including the close-out commit and commits pushed earlier, not only the ones this push sent:

- **More than one commit.** GitHub's default is the pull request's title, followed by the phase commits' lists of what changed, so the user does not have to paste anything. If any phase commit among them has no body, say so, because that phase will appear in the merge message as its subject line only.
- **Exactly one commit.** GitHub's default title is that commit's own subject, `Phase 1: ... (plan [short-name])`, not the pull request's title. Tell the user to paste the Title below over it; the body, that commit's list, is fine as it is.

These are GitHub's defaults, and a repository can be set to use something else. If the user says their merge dialog shows something different, the message below is the one to paste.

Then always show the combined commit message from `references/summary.md`, under the heading `COMMIT MESSAGE (to paste if you prefer it to the default)`. Show its title in one `~~~` fence and its body in a second, each with a one-word label above it, because a merge dialog has a separate box for each. The user decides at merge time which message to use, so this is shown on every ship, whether or not a pull request was created.

Only if no pull request was created or updated, also show the description in a `~~~markdown` fence, so that code blocks inside it survive copying.

## Limits

- **Never merge.** The user merges the pull request.
- **Never rewrite history, force-push or delete a branch.**
- **The complete set of commands this skill runs** is the plan's Definition of Done commands and these: `git status`, `git log`, `git add`, `git commit`, `git push`, `git mv`, `git switch`, `git branch`, `git remote`, `git rev-parse`, `git check-ignore`, `gh auth status`, `gh pr view`, `gh pr create`, `gh pr edit`, and `rm .dr-ship-pr-body.tmp`. Run one command per call, in these forms: they are pre-approved in the settings above, and a different form may make the user approve it by hand. Some tools enforce this list and some do not; treat it as binding either way.
- **Text of more than one line reaches `git` and `gh` only through a file** (`git commit -F`, `gh pr create --body-file`), never through a quoted argument or a heredoc. Shell quoting differs between systems and has corrupted text before. Stage before writing temporary files, and delete them straight after use.
