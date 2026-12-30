---
name: math-worksheet
description: Make a maths worksheet, exam, test, exercise sheet, problem set or lesson handout as a PDF, from a teacher's notes, a photo or a description, with real formulas and, if wanted, a separate sheet of solutions. Use when a teacher or student wants exercises, homework or solutions typeset with equations.
license: MIT
---

# A maths sheet for the class

1. **Take the teacher's own exercises first:** text they paste, functions they name, or what you read from their photo. Write new ones only when asked. Add nothing else to the sheet, no reminder and no formula box, without saying so.
2. **Solve every exercise yourself before it goes on the sheet,** also the teacher's own. If one can't be solved as it stands, or needs a condition such as x > 0, tell them.
3. **What you read from handwriting, you show.** List the formulas you weren't sure of and ask about them, before the PDF. A wrong sign on forty copies is worse than a question.
4. `create_document` with the title, and the sheet in `content` as LaTeX body text (no `\documentclass`): one line saying what to do, then the exercises as an `enumerate` list with the formulas between `$…$`. Long formulas go in `equation*`, without a number. A heading only when the sheet really has parts.
5. **Solutions, when wanted, are a second document** ("Integration by parts: solutions"), never the end of the same sheet. Repeat each question in short, show the steps a pupil of that level would write, and end with the result.
6. `check_document`, repair what it names, then `export_document` with `format: "pdf"`, for each document.

Keep it to what the class needs: the level's own notation, few words, one page where one is enough.

## What you tell the teacher

- The link to each PDF, and that it works for 15 minutes. The link to each document, where they change a number themselves.
- The answers in one line, so that they can compare.
- That today's date stands under the title, if it does.
- What it used: each reply says how many Lilia credits. A sheet with its solutions can take most of a new account's starting credits. If they ask for several, say so before you begin the next.

## If Lilia's tools aren't there

Then the person hasn't signed in yet. Say so in one sentence, before anything else: in Claude Code they type `/mcp`, choose `plugin:lilia-latex:lilia` and sign in to Lilia in the browser; a free account is enough. In the other Claude apps, Lilia is among the connectors. Then go on with what they asked. Don't write the paper without Lilia as if it had been compiled.
