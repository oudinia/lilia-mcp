---
name: journal-format
description: Put a paper into the LaTeX format of a journal or conference, such as IEEE, Elsevier, ACM, Springer LNCS, APS, AIP, AMS, IOP or SIAM, or move a rejected paper from one publisher's template to another. Use when somebody names a journal, a template, a document class or a submission.
license: MIT
---

# Another journal's format

1. Find the paper (`list_documents`), or bring it in: `import_document` for a .tex, a project .zip or a Word file. A new one begins with `create_document`.
2. Choose the profile, and `set_venue` with its id:

| Publisher | Ids |
|---|---|
| IEEE | `ieee-conference`, `ieee-journal` |
| Elsevier | `elsevier-review` |
| ACM | `acm-sigconf-review`, `acm-journal-review` |
| Springer LNCS (conference books) | `lncs-submission` |
| APS, AIP, AMS | `aps-review`, `aip-review`, `ams-journal` |
| IOP, SIAM | `iop-review`, `siam-review` |

   For the accepted version, some have a `-final` id beside `-review`. All of them, in words, stand in the help on Lilia's website, on the page "Which journals and conferences can Lilia format a paper for?". Springer's own journals (`sn-jnl`) aren't among them: say so, and offer the plain LaTeX to put into the publisher's file.
3. `check_document`. Its `publisher` part names what the journal still wants. Repair what is form: a table nobody refers to, a missing label. **Ask for what only the author knows: authors, institutions, keywords. Offer to draft an abstract from the paper, never write one unasked.** Authors and keywords go in with `set_title`.
4. Look at the title block: every author with the right institution, abstract, keywords. Going from one column to two, name the wide formulas and tables to look at.
5. `export_document` with `format: "zip"`, also when something is still missing, if the person wants it: then say first what the journal would send back. The link works for 15 minutes.

`set_venue` with an empty profile takes the format off again. The author's words don't change. Page limits and word counts are set by each journal: tell the person to check its guide for authors.

## If Lilia's tools aren't there

Then the person hasn't signed in yet. Say so in one sentence, before anything else: in Claude Code they type `/mcp`, choose `plugin:lilia-latex:lilia` and sign in to Lilia in the browser; a free account is enough. In the other Claude apps, Lilia is among the connectors. Then go on with what they asked. Don't write the paper without Lilia as if it had been compiled.
