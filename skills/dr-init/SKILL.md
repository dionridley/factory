---
name: dr-init
description: Set up a project for the dr-roadmap, dr-plan, dr-gate, dr-ship and dr-research skills, or refresh an earlier setup. Creates the `_project/` folders and writes one managed section into AGENTS.md with the rules for working with plans and roadmaps. Use when the user asks to initialise, set up or update a project for these skills, for example with /dr-init.
argument-hint: "(none; run in the project root)"
allowed-tools: Read Write Edit Glob Grep AskUserQuestion
---

# Set up a project for plans, roadmaps and research

This skill prepares the current project for planned work, for roadmaps and for research. It makes two kinds of change, and it shows both to the user before making either:

- **Folders.** `_project/plans/draft/`, `_project/plans/in_progress/`, `_project/plans/completed/`, `_project/roadmaps/`, `_project/docs/`, `_project/research/` and `_project/resources/`.
- **One managed block in `AGENTS.md`.** The rules for working with plans and roadmaps, held between two marker comments. The block's text is `references/agents-block.md` (relative to this skill's directory), used exactly as it stands.

Everything else in the project belongs to the user. Do not reword, reorder or tidy anything outside the managed block, and leave other folders under `_project/`, any existing plans, any existing roadmaps and any existing research alone.

Use the file tools only. This skill runs no shell commands, makes no commits and deletes no files.

## 1. Look

Read what is there before deciding anything:

- `AGENTS.md` at the project root: missing, or present with what in it.
- Which of the seven folders exist, and which of them hold a `.gitkeep` file. Find out with the file-search tool, not by listing directories in a shell.
- Whether `CLAUDE.md`, `.claude/CLAUDE.md` or `CLAUDE.local.md` exist.

## 2. Work out the changes

**Folders.** Every one of the seven folders holds an empty `.gitkeep` file, so that git keeps the folder even when nothing else is in it. For each folder that has none, plan to write one. That creates a folder that is missing, and it adds the file to a folder that already exists, including one that already holds other files. Plans move out of `draft/` and `in_progress/`, so a folder with files in it today can be empty later. Leave an existing `.gitkeep` and everything else in the folder as it is.

**`AGENTS.md`.** Read `references/agents-block.md`, then find which of these cases applies:

- **No `AGENTS.md`.** Create it with the title `# AGENTS.md`, one sentence saying the file gives guidance to coding agents working in this repository, and then the block.
- **The block is already there and matches the template exactly.** Nothing to do.
- **The block is there but differs from the template.** Replace everything from the start marker to the end marker with the template.
- **Sections from the older project-management plugin are there.** Replace them with the block, as described below.
- **Other content, and none of the above.** Add the block at the end of the file, after a blank line.

Ignore anything inside a fenced code block when looking for markers. Files often quote marker comments as examples, and those are the user's text.

**Replacing the older plugin's sections.** That plugin wrote a region you can recognise by both of its ends:

- It starts at the HTML comment that contains the line `Plugin: project-management`. If the line `<!-- Plugin-managed sections added by /dr-init -->` sits just above that comment, the region starts there instead, along with a `---` rule directly above it.
- It ends at the line `<!-- End of plugin-managed section -->`, and includes the comment on the next line that begins `<!-- Content above this line is managed by /dr-init` if there is one.

Inside that region, keep the `# AGENTS.md` title and the sentence under it if they are there. Replace the rest of the region with the block. Everything before the region and after it stays exactly as it is.

If you cannot find both ends outside fenced code blocks, do not guess. Tell the user what you found and ask how to proceed.

**`CLAUDE.md`.** When a `CLAUDE.md` exists at the project root, Claude Code reads it and does not read `AGENTS.md`, so the rules above would never load. If the file does not already contain a line that reads `@AGENTS.md`, plan to offer adding that line at the top; it makes Claude Code load `AGENTS.md` as well. Never add it a second time. Do not move or delete anything in `CLAUDE.md`. For `.claude/CLAUDE.md` or `CLAUDE.local.md`, change nothing and warn the user that those files can also keep `AGENTS.md` from being read.

## 3. Show the changes and ask

If there is nothing to change, say the project is already set up and stop. Write nothing.

Otherwise list what will happen: the folders to be created, the existing folders that will gain a `.gitkeep`, what will change in `AGENTS.md` (created, block added, block refreshed, or older sections replaced, naming the older sections that will go), and the `CLAUDE.md` line if it applies. Then ask once whether to apply, using a structured question tool if one is available and plain text if not. Offer: apply, apply without the `CLAUDE.md` line (only when that line was proposed), or cancel.

## 4. Apply and report

Make exactly the changes that were shown. Then say briefly what was created and changed, and add whichever of these apply:

- The project's test, lint and typecheck commands are worth recording in `AGENTS.md`, because `/dr-plan` reads them when it writes a plan's Definition of Done.
- Any `.claude/CLAUDE.md` or `CLAUDE.local.md` warning.
- If older plugin sections were replaced: plans written by the older plugin keep their old format and are left alone.

Do not commit. The user reviews and commits the changes themselves.
