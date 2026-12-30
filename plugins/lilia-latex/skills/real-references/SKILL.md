---
name: real-references
description: Add references that really exist, looked up by DOI, arXiv id or ISBN, and cite them in the paper. Use when somebody asks for citations, a bibliography, BibTeX or sources, wants to check whether references are real, or worries that an AI made them up.
license: MIT
---

# References that exist

An AI remembers what a reference looks like, not whether it exists. So nothing goes into a bibliography from memory.

1. For each paper, get an identifier: a DOI, an arXiv id or an ISBN. From the person, or from a search you really made. **Never write a DOI from memory as if you knew it.** If you propose one, say that it still has to be looked up.
2. `add_reference` with that identifier, one call for each. Lilia looks it up and writes the entry from the official record.
3. **Compare the title that comes back with the paper you meant.** A real DOI can belong to another paper. If you proposed it and they differ, take it out again: `restore_version` with the `undo.versionId` of that reply. If the person gave the DOI and the title doesn't fit the subject, keep it and ask whether they meant this one.
4. "Lilia found no work for that DOI": tell the person plainly that this reference couldn't be found, and leave it out. Don't replace it with another one in silence.
5. Cite where the claim stands: `get_block` for the paragraph, then `edit_block` with `@cite{key}` in the sentence, and the key that came back.
6. **Only cited references print.** Say which of them are in the bibliography file but not in the printed list, and ask where they belong.

At the end, a short table: what was found, with title and year, and what wasn't. Add the one thing a DOI doesn't prove: that the paper says what the sentence claims. That is for the author to read.

## If Lilia's tools aren't there

Then the person hasn't signed in yet. Say so in one sentence, before anything else: in Claude Code they type `/mcp`, choose `plugin:lilia-latex:lilia` and sign in to Lilia in the browser; a free account is enough. In the other Claude apps, Lilia is among the connectors. Then go on with what they asked. Don't write the paper without Lilia as if it had been compiled.
