---
name: dr-gate
description: Close a phase of an implementation plan in `_project/plans/in_progress/`. Runs the plan's Definition of Done, runs independent review where it is planned or warranted, and writes the phase's Result into the plan. Use at the end of every phase while executing a plan, before starting the next phase or calling the plan finished. Also load it before doing any further work on a plan whose phases are all closed, such as a fix requested before shipping.
argument-hint: "[plan path] [phase number]"
allowed-tools:
  - Read
  - Write
  - Edit
  - Grep
  - Glob
  - Agent
  - Skill(code-review)
  - Skill(factory:dr-gate)
  - Bash(git status *)
  - Bash(git diff *)
  - Bash(git log *)
  - Bash(git rev-parse *)
  - Bash(git check-ignore *)
  - Bash(git branch --show-current)
  - Bash(git switch -c *)
  - Bash(git add *)
  - Bash(git mv *)
  - Bash(git commit *)
  - Bash(rm .dr-gate-commit.tmp)
  - PowerShell(git status *)
  - PowerShell(git diff *)
  - PowerShell(git log *)
  - PowerShell(git rev-parse *)
  - PowerShell(git check-ignore *)
  - PowerShell(git branch --show-current)
  - PowerShell(git switch -c *)
  - PowerShell(git add *)
  - PowerShell(git mv *)
  - PowerShell(git commit *)
  - PowerShell(rm .dr-gate-commit.tmp)
---

# Close a phase

A phase is closed when three things are true and written down: the project's checks pass, every acceptance criterion has evidence behind it, and any independent review has run and its findings have been dealt with.

The user was not watching while you worked. The Result you write is how they audit the phase afterwards, so it has to let them tell what was checked from what was assumed.

Work through the parts below in order. If the plan and phase were not given, use the plan in `_project/plans/in_progress/` and the phase you have just finished; ask if that is ambiguous.

## 1. Run the Definition of Done

Run every command in the plan's Definition of Done. All of them must pass. If one fails, fix the cause and run it again; the phase stays open while anything fails.

Do not make a check pass by weakening it (skipping or deleting a test, loosening a lint rule, widening a type). If you believe a check is wrong, leave it failing and ask the user.

## 2. Check each acceptance criterion

For every acceptance criterion in the phase, confirm that it holds and note how you know: the command you ran and what it returned, or the file and line that shows it. You choose how to check. Prefer a test that exercises the behaviour over reading the code and reasoning that it should work.

If you could not check something, say so. It goes under "Not verified" with the reason, and it is not described as met.

A criterion marked `(needs the user)`, or one that only the user can confirm, does not stop the work. Check everything about it that you can, record it under "Not verified" as waiting for the user, and carry on. "Carrying on" at the end of this skill says when to ask.

## 3. Write the draft Result

Write the Result into the plan now, in place of the placeholder comment at the end of the phase, using the format in part 6. Leave out the `Closed` and `Review` lines; those are added last. The reviewers treat this draft as the claim they are testing.

## 4. Decide whether independent review runs

Independent review runs when any of these is true:

- The phase's review plan says yes.
- This is the final phase. The review then covers the whole plan's changes, not only this phase's. In a spike, the final review is the verifier alone, because the code is thrown away.
- The change you actually made warrants it, whatever the plan expected. It touched a data schema or migration; authentication, permissions, cryptography or input validation; a shared module or a public interface other code depends on; or it turned out much larger than, or different from, what the plan described.

You may add a review the plan did not ask for. You may not drop one it did. If a planned review seems pointless, run it anyway and say so in the Retro, so the next plan can be flagged better.

If no review is needed, go to part 6 and record `not required` with the reason.

## 5. Run the review and deal with the findings

Start both reviewers at the same time, each as a subagent with a fresh context (not a copy of this conversation), and wait for both reports:

- `factory:phase-verifier` checks the phase's acceptance criteria against the repository.
- `factory:code-reviewer` reads the changes for bugs, test quality and language guidelines. It does not run tests or builds, so the two do not collide in one working tree.

In Codex, spawn the agents named `phase-verifier` and `code-reviewer` with no conversation history. Both are reporters only: they read and run checks, and do not edit anything.

**Which model they run on.** Both agents default to Opus. If you are running on Opus or Fable, leave the model unset. If you are running on anything else, pass `sonnet` as the model when you start them. The effect is that the reviewers match your model, except that a Fable session gets Opus reviewers.

Give each one the plan's path, the phase number and the list of files this phase changed. Earlier phases are already committed, so this phase's changes are the uncommitted changes in the working tree. For the final phase, say that the review covers the whole plan, and give them the base to compare against: the parent of the plan's first phase commit. Mention anything you are unsure about. Do not tell them what you expect them to conclude.

**At the final phase in Claude Code, also run the built-in code review.** Invoke the `code-review` skill with no arguments, at the same time as the two reviewers. On the plan's branch its default scope, the branch's commits plus uncommitted changes, is the whole plan. Do not pass it a commit id: given a single id, it reviews that one commit and nothing else. It was built independently of this plugin, so it is a second opinion on the same code and may catch what `factory:code-reviewer` misses. It reports only: do not pass `--fix` or `--comment`. Skip it for a spike. In a harness that does not have it, carry on without it and say in the Result that it was not available.

Then work through what comes back.

- **You wrote this code, so you will be inclined to explain findings away.** Check each one against the repository before deciding.
- **Every finding gets an outcome,** recorded in the Result: fixed, deferred, or rejected with the reason. Defer a finding only to a named later phase of this plan or to the user for a decision. If you judge a finding not worth acting on, reject it and say why; do not defer it to an unnamed follow-up. Where two reviewers report the same problem, record it once.
- **You may overrule a reviewer.** A reviewer starts from a fresh context, sometimes on a smaller model than yours, and will sometimes be wrong. If you have checked a finding against the repository and it does not hold, reject it and record why, specifically enough that the user can see what you checked. This applies to failed criteria and blocking findings too.
- **Anything still deferred when the plan ends keeps the plan open,** whatever its severity. The plan stays in `in_progress/` and shipping is held until the user decides.
- **After fixing anything, run the Definition of Done again.** If the fixes were more than small corrections, run the reviewer that raised them again.
- **After two rounds with findings still unresolved, stop and ask the user.**

If the reviewers cannot be started, do not review your own work in their place. Try once more, then stop and tell the user. If they tell you to continue without review, record `could not run` with the reason and note that the user approved continuing.

## 6. Write the final Result

Finish the Result under the phase. The heading and the field labels are fixed, because the user's searches and later tooling rely on them.

```
#### Result

- **Changed:** [files or areas this phase touched]
- **Checks:** `[command]` gave [outcome]; `[command]` gave [outcome]
- **Criteria:**
  - [criterion]: [how it was checked, as a command and its outcome or a file:line]
- **Not verified:** [what could not be checked and why, or "nothing"]
- **Deviations:** [where the work differed from the plan and why, or "none"]
- **Review:** [ran | not required | could not run], [summary or reason]
  - [severity] [finding] ([reviewer]): [fixed | deferred to ... | rejected, because ...]
- **Closed:** YYYY-MM-DD
```

- **`Closed`** is the last line of the Result, takes today's date from the environment, and is written only when everything above it is settled. A phase without a dated `Closed` line is still open.
- **`Review`** starts with exactly one of `ran`, `not required` or `could not run`. After `ran`, give each reviewer's verdict in a few words, then one sub-line per finding with its outcome. At the final phase that includes the built-in code review, or a note that it was not available. If the review was one you added, say what prompted it.
- **Each finding line starts with its severity in square brackets,** then the finding, the reviewer that raised it, and the outcome. The severity is `[failed criterion]` for a criterion the verifier failed, and `[blocking]`, `[should fix]` or `[note]` for everything else. A finding the built-in review marks important is `[blocking]`. Shipping reads these words to tell the user what is still open, so use them exactly.
- **Keep it short.** One line per criterion is normal. This is a record of diligence, not a log of everything you did.

## 7. After the final phase

Skip this part unless the phase you just closed is the last one. When it is:

1. Re-read every phase's Result. Each finding that was deferred and each item under "Not verified" must now be resolved, or listed for the user as outstanding. Where a deferred finding has since been dealt with, add `; resolved in Phase N` to the end of its line, so it no longer reads as open. Also list for the user any failed criterion or blocking finding you rejected, so they can see where you overruled a reviewer.
2. Tick each success criterion in the plan that is met (in a spike, each question that is answered), with a few words on how it was confirmed. Leave any that are not met unticked and tell the user.
3. Write the Retro: what worked, what didn't, and what a future plan should do differently. Short and specific.
4. If the `Roadmap` field in the plan's header names a roadmap, make the roadmap update now; "The roadmap update" below says how. A plan whose field reads `none`, or that has no such field, did not come from a roadmap, and there is nothing to do.
5. If everything is resolved, with no deferred finding left unmarked and the roadmap update made, set the plan's `Status` to completed and move the file to `_project/plans/completed/`, changing the date at the start of its file name to today's as you move it (`YYYY-MM-DD-short-name.md`, with the short name unchanged). Use `git mv` when git tracks the file, so the move and the new name are one rename. Then tell the user it is ready to ship. If anything is unresolved, leave the plan where it is and tell the user what is outstanding.

### The roadmap update

A plan written from a roadmap names it in the `Roadmap` field of its header and lists, under "Roadmap update", the edits it owes that roadmap. They are made here, with the Retro, so that the roadmap is brought up to date by the same plan that did the work and on the same branch. The roadmap on the default branch then changes when the plan's pull request is merged, and not before.

The roadmap is the record of what is left to build. A milestone it still shows as open will be planned and built a second time, so a plan is not finished until this is done.

- **If the plan names a roadmap and has no "Roadmap update" section, write one first,** just above the Retro. Start it with the roadmap's path and the milestone, then these lines, each as an unticked box: record this plan in the map against its milestone or part; add to the Notes of later milestones what they need to know from this work; set the roadmap's `Status` to `completed` if every milestone is now `done` or `dropped`.
- **Record the plan in the milestone's Plans cell** as `[short-name] (done YYYY-MM-DD)`, or `B: [short-name] (done YYYY-MM-DD)` for one part of a milestone, leaving the other parts as they are. The date is the day the plan's last phase closed. Set the milestone's status to `done`, or to `part done` while a part remains.
- **Make each edit the section lists, in the roadmap file, and tick its line** with a few words on what you wrote. A line whose condition does not hold, such as completing the roadmap while milestones remain, is ticked and marked `does not apply`, with the reason.
- **Make them whether or not the plan is staying open.** If the plan has anything unresolved, also add a line to this milestone's own Notes naming what is outstanding, so that the roadmap does not claim more than the plan does.
- **Notes are added to, never rewritten.** Start each note with the plan's short name, for example `(sync-engine) the sync endpoint returns 202 and finishes in the background`. Write what a later milestone's planner needs and would not find out quickly from the code.
- **Change nothing else in the roadmap.** Its destination, requirements, other milestones and their order belong to the user and the `dr-roadmap` skill. If the work showed that a later milestone is wrong, say so in that milestone's Notes and tell the user when you report.
- **Update the roadmap's `Updated` date.**
- **If the roadmap file cannot be found** at the path the plan gives, or its map has no such milestone, do not guess at another file. Leave the lines unticked, leave the plan in `in_progress/`, and tell the user.

## 8. Commit the phase

Every closed phase gets one commit, so each phase has its own diff and its own point to roll back to.

- **Refer to the plan by its short name.** That is the plan's file name without the date at the start and without `.md`: `2026-03-04-password-reset.md` is the plan `password-reset`. The date in the file name changes when the plan is completed, so it is never part of a branch name or a commit message.
- **Use the command forms named here, one command per call.** This skill pre-approves them so that the run is not stopped by a permission prompt: `git status`, `git diff`, `git log`, `git rev-parse`, `git check-ignore`, `git branch --show-current`, `git switch -c`, `git add`, `git mv`, `git commit` and `rm .dr-gate-commit.tmp`. A different form, such as `git checkout -b`, or several commands chained with a change of directory, may make the user approve it by hand.
- **Work on a branch.** Find the current branch with `git branch --show-current`. If you are on `main` or `master`, create the plan's branch first with `git switch -c plan-[short-name]` and tell the user. Uncommitted changes carry over.
- **Commit this phase's changes and the plan file together.** The subject line is `Phase N: [phase name] (plan [short-name])`. The `(plan [short-name])` suffix is how the plan's commits are found later, so keep it exact. For the last phase, the commit also carries the Retro, the plan's move to `completed/` under its new name, and the roadmap file if the roadmap update changed it.
- **Give the commit a body that lists what changed.** After a blank line, write one line for each change that matters, starting with `- `, in the past tense, with no full stop. For example, `- Added a not-found page for unknown paths with a link home`. When the pull request is squash-merged, the default message is put together from these bodies, one phase after another, so they become the project's history. Write them for someone reading that history: what changed in the code and its behaviour. Leave out the plan file, the checks and the review; a fix that came out of review is described as the change it made. One or two lines is right for a small phase, and eight is the most for any phase.
- **Pass the commit message through a file.** Stage first, then write the message to `.dr-gate-commit.tmp`, commit with `git commit -F .dr-gate-commit.tmp`, and delete the file straight away with `rm .dr-gate-commit.tmp`. Never stage that file. A message of more than one line given as a quoted argument is corrupted by shell quoting on some systems.
- **Include the plan file even when it is new.** A plan that has never been committed is untracked, and it still belongs in this commit. Leave it out only if git ignores it (`git check-ignore` reports the path).
- **Stage only what this phase changed.** Leave unrelated changes in the working tree alone.
- **Do not push.** Pushing and opening a pull request belong to shipping.

## Work after the last phase is closed

Sometimes more work is needed once every phase is closed: the user chooses to finish something before shipping, gives a decision on a deferred finding, or asks for a fix. That work is part of the plan and is recorded like the rest of it. Do not make the change loose, and do not reopen or rewrite a closed phase.

- **Add a follow-up phase first.** Before changing any code, add a new phase after the last one, named `Phase N: Follow-up: [what]`, with an outcome, acceptance criteria and a review plan, like any other phase. Keep it as small as the work.
- **Bring the plan back if it has moved.** If the plan is already in `completed/`, move it back to `in_progress/` with `git mv`, keeping its file name, and set its status before starting. It takes a new date when it is completed again. If its branch has already been merged, this is new work; suggest a new plan instead.
- **Do the work, then close the phase with this skill as usual.** It is now the final phase, so it is reviewed. Tell the two reviewers that it is a follow-up and that the earlier phases were reviewed when they closed; they review this phase’s changes, which are the uncommitted ones. The built-in code review is not repeated for a follow-up unless the change is substantial.
- **Mark what it settles.** In the earlier Result, add `; resolved in Phase N` to the end of each deferred finding this phase deals with. That marker is the only edit made to a closed phase.
- **Finish the plan again.** Part 7 applies once more. Add to the existing Retro; do not rewrite it. If the plan has a roadmap update, add to the roadmap's Notes whatever the follow-up changed, including a line saying that something recorded there as outstanding is now resolved.
- **A roadmap update that was missed is not new work.** Shipping checks for it and offers to make it there, in its close-out commit. If the user asks for it outside shipping, make the update as part 7 describes, with no follow-up phase. Commit the plan file and the roadmap file alone, with the subject `Roadmap update (plan [short-name])` and no body.

## Carrying on

A plan in `in_progress/` is approved work, and the user expects it to run from its first phase to its last without them. After closing a phase that is not the last, start the next one straight away. Do not end your turn to report progress or to ask whether to continue; the Results in the plan are the progress report.

Stop for the user in the middle of a plan only for one of these:

- This skill or the reviewers cannot be used, after the one retry in part 5.
- A Definition of Done check that you believe is wrong (part 1).
- Findings still unresolved after two rounds of review (part 5).
- A question still listed under Blocking in the plan, or work the plan does not cover.

**Anything else that needs the user waits until the end.** That covers a criterion only the user can confirm, such as how something looks to them, and a finding you defer to the user for a decision. Do not ask when you reach it. Check what you can check yourself, record the item under "Not verified" as waiting for the user, and keep going. When the last phase's review is finished, its findings are dealt with and the Retro is written, ask about all of these items together, once. Then tick what the answers confirm and finish parts 7 and 8. If nothing is waiting, ask nothing.

When the next phase is finished, invoke this skill again. Do not close a phase from your memory of these instructions: in a long session they may no longer be in your context, and a fresh load is cheap.
