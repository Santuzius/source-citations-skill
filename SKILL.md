---
name: persistent-source-notes
description: How to link and cite sources in anything that lasts - links on facts, figures and prices in Markdown, Word, HTML and spreadsheets, only on wording the linked page states, and full references in code comments, docstrings and notebooks with the short citation form in running text. Use whenever a written answer, document, comment, docstring or notebook cell states facts taken from a source.
---

# Persistent source notes

## Links in documents

In formats that support links (Markdown, Word, HTML, spreadsheets), link the relevant facts, figures and prices to their sources without being asked:

- A link may only sit on wording the linked page states. Open the page and compare it first; a search snippet is not enough.
- Reword your own conclusions to what the page says, or mark them as uncertain ("apparently"). Name forum-only evidence as such.
- If a source contradicts the text or supports only part of it, say so instead of linking anyway. If no readable source exists, leave the claim unlinked and say so.
- Documents with a bibliography cite as usual.

## References in code and notebooks

In code comments, docstrings and notebook markdown cells:

- Full reference in the form `A. Gandy and G. Hahn, "MMCTest - A Safe Algorithm for Implementing Multiple Monte Carlo Tests", arXiv:1209.3963.`, as far as the data exist, taken from the project's bibliography. Never complete it from memory; if a source is missing there, leave the text and say so.
- Placement: in a notebook, including a jupytext percent script, in the last markdown cell under `## Sources`, one bullet per source. In a pure script or module in the header (module docstring) after the summary paragraph: `Source: ...` for one, `Sources:` with one bullet each for several.
- In running text the short form as the LaTeX citation renders it, with no brackets around the year: `Kendall 1954`, `Huber et al. 2023`. Where the document cites with one name (`maxcitenames=1`), two authors are also "et al.". In a notebook an existing link keeps the short form as its text: `[Huber et al. 2023](https://doi.org/10.35097/1192)`.
- Web pages, tariff sheets and data portals without a bibliography entry stay inline links. Software libraries are not sources.
