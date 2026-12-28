---
name: word-to-latex
description: Turn a Word document (.docx) into LaTeX with its equations, tables, pictures and footnotes, and check that it compiles. Use when somebody has a Word file and wants LaTeX, a .tex file, an Overleaf project or a journal's LaTeX template, or asks how to convert Word equations to LaTeX.
license: MIT
---

# From Word to LaTeX

1. **Bring the file in.** With the file at hand: `import_document` with its name and its content in base64. If you can't pass the file on, `start_import` gives a link where the person drops it; then follow it with `import_status`.
2. **Read what came in** with `get_outline`, and the `warnings` of the import. Compare with what the person told you: headings, number of formulas, tables, pictures.
3. **Say what didn't come in, before anything else.** Formulas made with MathType or the old equation editor aren't read; their place is marked in the text. Citations from Zotero, Mendeley or EndNote arrive as text. Pictures in EMF or TIFF are missing.
4. `check_document`, and repair what it names.
5. For a journal, continue with the skill journal-format. Else `export_document` with `format: "zip"`: main.tex with its pictures, ready for Overleaf.

If the person only wants the files and no account, tell them about the free converter: https://liliaeditor.com/tools/word-to-latex

Don't retype formulas from memory when one is missing: ask for it, or for a picture of it.
