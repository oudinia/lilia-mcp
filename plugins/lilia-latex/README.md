# Lilia LaTeX

Write papers, theses and maths worksheets in LaTeX without writing LaTeX. You say what you need; Claude works in [Lilia](https://liliaeditor.com), an editor for papers with formulas, and Lilia compiles the result before you get it.

## What it does

| Skill | Ask for example |
|---|---|
| **latex-paper** | "Write up these results as a short paper and give me the .tex file" |
| | "This .tex file doesn't compile. Repair it and give me the PDF" |
| **word-to-latex** | "Turn this Word file into LaTeX, with its equations" |
| **journal-format** | "My paper was rejected. Put it into IEEE's journal format" |
| **real-references** | "Add these DOIs to my bibliography, and tell me which don't exist" |
| **math-worksheet** | "Make a one-page exercise sheet from my notes on integrals, and the solutions apart" |

You get a paper you can open and edit in Lilia, and files to take away: `.tex`, a `.zip` for Overleaf, a PDF, or Word (with bought credits).

## What you need

A free Lilia account. **The first time, sign in:** in Claude Code type `/mcp`, choose `plugin:lilia-latex:lilia` and follow the browser. In the other Claude apps, open Lilia among the connectors. Some actions use Lilia credits; each answer says what it used, and [the page about credits](https://liliaeditor.com/credits) has the list.

## What it runs, and where your text goes

The plugin holds five text files with instructions, and the address of Lilia's connector, `https://editor.liliaeditor.com/api/mcp`. It runs no program on your computer and changes no settings.

What Claude writes into your paper, and the files you give it to import, are sent to Lilia and stored in your account, until you delete them. References are looked up by their DOI, arXiv id or ISBN at Crossref, DataCite, arXiv and Open Library. PDFs, scans and photos that you import are read by Mathpix. Nothing is sent anywhere else by this plugin. [Privacy](https://editor.liliaeditor.com/legal/privacy).

## Help

[Help articles](https://liliaeditor.com/help) · [How to connect Claude](https://liliaeditor.com/help/connect-claude) · [All journals](https://liliaeditor.com/help/journal-list) · [Word to LaTeX without an account](https://liliaeditor.com/tools/word-to-latex) · contact@liliaeditor.com
