---
name: dr-research
description: Research a topic on the web and write it up as a small site of linked HTML pages under `_project/research/`, or go deeper on research that is already there. Use when the user asks for research to be written up or kept (for example with /dr-research), or asks to extend, deepen or correct research in `_project/research/`. When the user asks you to research something and does not say whether to keep it, do not load this skill or start searching yet: first ask whether they want formal research written up with this skill, or an answer in the conversation. Not for a quick question or a lookup.
argument-hint: "[what to research] | [research folder + what to go deeper on]"
allowed-tools: Read Write Edit Glob Grep AskUserQuestion WebSearch WebFetch
---

# Research

Research here is something the user will come back to: pages they read in a browser, move around in, and return to when a question comes up during the work. Think of it as building a small reference site for one topic, with a home page, contents, and links between pages and back to the home page.

The user reads it to learn and to decide. Write for that reader: detailed enough to act on, organised so they can find things, and honest about what is known, what is estimated and what was not found.

You will be asked for one of two things. Work out which from the request.

- **New research,** from a description of what the user wants to know.
- **Going deeper,** when the request points at research already in `_project/research/`, or plainly continues it, and asks for more, or for a correction.

## Before anything else: check you can reach the web

Research depends on searching the web and opening pages. Any means counts: a search tool, a fetch tool, a browser tool, or a sub-agent that fetches pages for you. If this session has no way to do both, stop and say so. Write nothing. Research written from memory, with a list of sources nobody opened, is a false record, and it is worse than no research because it looks checked.

## Agree an outline, once

Start from what is already in the conversation; do not make the user repeat it. Ask a question first only when the request could mean two quite different pieces of research.

Then show a short outline as ordinary output:

- **The questions** the research will answer, most important first.
- **The shape:** how many pages, and their titles, grouped into chapters if there are chapters.
- **What is left out,** if the topic is wider than what you plan to cover.
- **The folder** it will be written to.

Ask once whether to go ahead, with a structured question tool if one is available and plain text if not. Offer: go ahead, adjust, or cancel. Asking through the tool keeps this in the same turn, so the work that follows is not interrupted by permission prompts.

If the user asked in plain words only for something to be researched, with no word about writing it up, and has not since chosen the write-up, offer a fourth choice in the same question: answer in the conversation instead. On that choice, write no pages and answer there. A user who typed the command has chosen the write-up.

This is the only planned stop. After the user agrees, work through to the end without reporting progress or asking whether to continue. Disagreement between sources, surprises and gaps are things to write down, not reasons to stop. Stop part-way only if the premise turns out to be wrong: the thing does not exist, or the question rests on a misunderstanding that changes what should be researched.

## The shape follows the question

Do not force every topic into the same set of files.

- **A narrow question** ("which of these two libraries handles X?") is one page, or a home page and two or three more.
- **A broad topic** ("everything I need to know to build X") is a home page and chapters. Each chapter is a numbered folder, `01-short-name/`, with its own `index.html` that introduces it and lists its pages.
- **Each page covers one thing** a reader might look up by itself. If a page needs more than about eight sections, it is probably two pages.

Say the size in the outline. HTML pages take longer to write than notes, and a forty-page site is a long run; the user should choose that knowingly.

## Doing the research

- **Go to where a fact comes from.** Prefer documentation, source code, the original paper or announcement, and first-hand reports over pages that repeat them.
- **Search in parallel** when the questions do not depend on each other, and go deeper where the user's main questions are. Stay brief on background.
- **Note the source at the moment you learn something,** so that the link can sit beside the claim when you write.
- **When sources disagree,** give both, say which you believe and why, and link both.
- **Ground it in the user's project where that applies.** A finding tied to their own files, versions and constraints is worth more than a general one.
- **When the research feeds a decision,** find the few claims the answer rests on, the ones that would change the answer if they were false. Check each against a second source that does not simply repeat the first, and search once for evidence against it. Say on the home page which claims held and which rest on a single source.

## What makes the research honest

- **A link at the claim.** Every fact that matters to the reader carries a link where it is stated, and each page lists its sources at the end.
- **Cite only pages opened in this session,** at the address that was opened. Never cite from memory, and never cite a page whose content you only know from a search result's summary.
- **A sub-agent's report is a summary, not the page.** It is enough for background. A claim the answer rests on needs the page's own words: read the page directly, or have the sub-agent quote the passage exactly. List in Gaps what was read only through summaries.
- **Measured or estimated.** A number either has a source or is marked `(estimate)`. Give version numbers and dates for anything that changes quickly.
- **Say what is missing.** The home page has a Gaps section: what was not covered, what could not be verified, which sources would not open.
- **Wording matches the evidence.** No "clearly" or "always" on something the research did not establish.

## Writing the pages

Read `references/pages.md` before writing any page (paths are relative to this skill's directory). It has the frame every page uses, the classes the stylesheet provides, and the rules for diagrams.

- **Folder.** `_project/research/YYYY-MM-DD-short-name/`. The date is today's, taken from the environment, and the short name is a few lowercase words joined by hyphens. The date does not change when the research is added to later. If `_project/research/` does not exist, write to it anyway and mention that `/dr-init` sets the project up.
- **Stylesheet.** Copy `assets/style.css` from this skill's directory, unchanged, to `style.css` at the top of the research folder. Use a shell copy, or read the file and write it with the file tools; either is fine as long as the copy is exact. Each research folder carries its own copy so that it can be moved or shared whole.
- **Pages.** Plain HTML, linked to that stylesheet, with no scripts and nothing loaded from outside the folder.
- **Navigation.** Every page links back to the home page and to the pages before and after it in reading order. Write the home page and the chapter overviews last, so that their contents match what was actually written.
- **Diagrams.** Inline SVG, drawn when a picture explains something better than text would. `references/pages.md` says when and how.
- **Images.** Link to an image; do not embed one from another site.

## Going deeper

Find the research folder the user means and read its home page and the pages the request touches. Agree an outline as for new research: what will be added or changed, and where it goes.

- **Add to the same folder.** A new angle is a new page or a new chapter. Do not start a second folder for the same topic.
- **Keep the navigation true.** Add the new pages to the contents on the home page and the chapter overview, and correct the previous and next links of the pages on either side.
- **If the new work overturns something already written,** correct it on the page where the reader meets it. Do not leave the old statement standing with a correction somewhere else.
- **Record it.** Add a dated line to the Changes list on the home page saying what was added or corrected, and update the date line on each page you changed.
- **Leave the stylesheet alone** if the folder already has one. The user may have changed it.

Research written by the older project-management plugin (folders holding `index.md` and `findings.md`) keeps its own format. Leave it as it is, and offer new research instead.

## Check the pages

- **Every link to another page points at a file that exists.** Check with the file-search tool.
- **Every `<svg>` has `width`, `viewBox` and an `aria-label`,** sits in a `<figure>` with a caption, and has no `fill=""` or `stroke=""` attributes.
- **If this session has a browser tool,** open each page that has a diagram, in light and in dark mode, and look at it. Overlapping boxes and arrows that cross text are invisible in the markup. If there is no browser tool, say in the summary that the diagrams were not looked at.

## Limits

- Research changes nothing in the project outside its own folder under `_project/research/`: no code, plans or other documents.
- Working files, such as pages downloaded to search through, stay out of the project. Put them wherever the user keeps scratch files, or in a temporary folder.
- It makes no commits. The user reviews and commits the pages.
- It does not act on what it finds. If the research points to a change, say so and leave the change to a plan.

## When you finish

Tell the user:

- the full path of the home page, to open in a browser;
- how many pages were written or changed;
- the answer, in a sentence, if the research was a question;
- the two or three findings that matter most, and anything that surprised you;
- what was not covered, and whether the diagrams were looked at in a browser.

Suggest going deeper only where the research left a real thread, and name it.
