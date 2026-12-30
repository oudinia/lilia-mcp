---
name: latex-paper
description: Write, edit, repair or compile a paper, article, report or thesis in LaTeX, and hand over the .tex file, an Overleaf .zip or a PDF, also an accessible (tagged) PDF. Use when somebody asks for LaTeX, a .tex file, a research paper or a thesis chapter, has a .tex file or an Overleaf project to change or turn into a PDF, has LaTeX that doesn't compile, or wants typed or handwritten notes set with real equations.
license: MIT
---

# A paper in LaTeX that compiles

The paper lives in Lilia: blocks the person can edit on a page, with real LaTeX underneath. Lilia compiles it, so you never hand over LaTeX that nobody has tried.

## A new paper

1. Settle what isn't said: the subject, the kind (article, report, book), the language. Ask only what you can't take from the conversation.
2. `create_document` with the title, and the first draft in `content` as ordinary LaTeX body text: `\section{…}`, paragraphs, `equation` and `align`, `table` with `tabular`, lists. No `\documentclass` and no packages: Lilia writes the preamble.
3. `check_document`. Read `problems`. Repair all of them with `edit_block`, then check once more: each check uses credits. Don't say that it compiles before it does.
4. Give the person the link to the paper, as its title, and one sentence on what is in it.

## A paper that exists

`list_documents` or `search_document` to find it, `get_outline` for the block ids, then the smallest change that does it: `edit_block`, `add_block`, `add_section`. Rewrite a whole paper only when asked to. Every edit can be taken back with `restore_version`; say so after a large one.

## A .tex file or a project they have

1. `import_document` with the file: a `.tex`, or the whole project as a `.zip`, pictures and `.bib` included. If you can't pass it on, `start_import` gives a link where the person drops it.
2. Read the import's `warnings` and `get_outline`. Say what didn't come in.
3. `check_document`. If it doesn't compile, say in plain words what was wrong, repair it, check once more.
4. Hand it over as below. Their own file isn't changed: the repaired one is a new file.

## Handwritten notes

Read the photo, write the text and its formulas as LaTeX body text, and create the paper as above. **List the formulas you weren't sure of and ask about them, before the PDF.** Mark what you can't read in square brackets.

## The file

- "the .tex file": `export_document` with `format: "tex"`.
- pictures or references too, or "for Overleaf": `format: "zip"`.
- a PDF: `format: "pdf"`. For readers who use a screen reader: `accessible: true`.

Give the link as a named link and say that it works for 15 minutes.

## Rules

- Their facts, numbers and results are theirs. Never invent data, results or quotations to fill a section: write what is missing in square brackets, and say where.
- References go in only through `add_reference` (see the skill real-references).
- Replies say how many Lilia credits an action used and how many are left. Say it in half a sentence at the end, and before a long job tell the person when the credits won't be enough. `whoami` shows them.

## If Lilia's tools aren't there

Then the person hasn't signed in yet. Say so in one sentence, before anything else: in Claude Code they type `/mcp`, choose `plugin:lilia-latex:lilia` and sign in to Lilia in the browser; a free account is enough. In the other Claude apps, Lilia is among the connectors. Then go on with what they asked. Don't write the paper without Lilia as if it had been compiled.
