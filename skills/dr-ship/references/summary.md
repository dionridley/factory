# Pull request description and commit message

Both are written from the closed-out plan: its Summary, each phase's Outcome and Result, the Decided list and the Retro. Read the plan file again before writing, so the text reflects its final state.

## Pull request description

The readers are reviewers who have not seen the plan. Tell them what changed and why, what to look at, and how it was checked. Synthesise; do not paste phase blocks.

Cover, in this order:

1. **Summary.** What this change does and why, in a few sentences. If the plan came from a roadmap, say which milestone of which roadmap this delivers, in one line, with the roadmap's path.
2. **What changed.** Grouped by feature or component, not by phase number.
3. **How it was checked.** The Definition of Done results and the independent review: which reviewers ran, what they found, and what was done about it. Reviewers should see findings that were rejected or shipped open, with the reason.
4. **Notes for reviewers.** Deviations from the plan, anything not verified, breaking changes, and follow-up work.

Use headings and short lists so it can be scanned. Use a table when changes fall into clear categories, and a collapsed `<details>` block for a long file list.

## Title

Three to six words, imperative mood, no full stop. For example, `Add password reset by email`.

It is the pull request's title. When the branch holds more than one commit, GitHub also uses it by default as the first line of the squash-merge commit, and the rest of that commit's message comes from the phase commits: each one carries a list of what changed, written when the phase closed, and the default message puts those lists together. When the branch holds exactly one commit, GitHub's default first line is that commit's own subject instead, so the user pastes this title over it.

## Commit message

Also write one combined commit message. It is shown at the end of every ship and by `/dr-ship summary`, as an alternative the user can paste into the merge dialog when they prefer it to the default:

- **Title:** the title above.
- **Body:** up to 20 lines, each starting with `* `, in the past tense, with no full stop. One line per change that matters, across the whole plan, with nothing listed twice. Do not pad to reach 20.

Show the title and the body in separate fences, because a merge dialog has a separate box for each.
