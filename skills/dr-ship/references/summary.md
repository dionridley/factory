# Pull request description and commit message

Both are written from the closed-out plan: its Summary, each phase's Outcome and Result, the Decided list and the Retro. Read the plan file again before writing, so the text reflects its final state.

## Pull request description

The readers are reviewers who have not seen the plan. Tell them what changed and why, what to look at, and how it was checked. Synthesise; do not paste phase blocks.

Cover, in this order:

1. **Summary.** What this change does and why, in a few sentences.
2. **What changed.** Grouped by feature or component, not by phase number.
3. **How it was checked.** The Definition of Done results and the independent review: which reviewers ran, what they found, and what was done about it. Reviewers should see findings that were rejected or shipped open, with the reason.
4. **Notes for reviewers.** Deviations from the plan, anything not verified, breaking changes, and follow-up work.

Use headings and short lists so it can be scanned. Use a table when changes fall into clear categories, and a collapsed `<details>` block for a long file list.

## Commit message

Its main use is the squash-merge commit when the user merges the pull request.

- **Title:** three to six words, imperative mood, no full stop. For example, `Add password reset by email`.
- **Body:** up to 20 lines, each starting with `* `, in the past tense, with no full stop. One line per change that matters. Do not pad to reach 20.

The title alone is the pull request title.
