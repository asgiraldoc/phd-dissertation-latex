# Temple University Dissertation — LaTeX project

**Author**: Axl S. Giraldo Cepeda
**Program**: PhD in Bioinformatics, Institute of Genomics and Evolutionary Medicine (iGEM), Temple University
**Committee**: see `metadata.tex`

## Engine & compilation

Compile with **XeLaTeX or LuaLaTeX** (recommended). A `pdfLaTeX` fallback is provided in `preamble/fonts.tex`.

Use **Biber** (not BibTeX) for the bibliography, because the project uses `biblatex` with `style=apa` (APA 7).

In Overleaf, set the **Compiler** (Menu → Settings → Compiler) to **XeLaTeX** or **LuaLaTeX**. Overleaf calls `biber` automatically when `biblatex` is detected.

Local build (from the project root):

```bash
# XeLaTeX (recommended)
latexmk -xelatex -interaction=nonstopmode -halt-on-error main.tex

# or LuaLaTeX
latexmk -lualatex -interaction=nonstopmode -halt-on-error main.tex
```

A minimal `.latexmkrc` equivalent (for older installations):

```bash
xelatex main
biber main
xelatex main
xelatex main
```

## Directory layout

```
.
├── main.tex                     <- master file; edit only to include/exclude chapters
├── metadata.tex                 <- title, author, committee, dates
├── preamble/
│   ├── fonts.tex                <- XeLaTeX/LuaLaTeX first, pdfLaTeX fallback
│   ├── geometry.tex             <- Temple 1.5" left, 1" top/right/bottom
│   ├── spacing.tex              <- double spacing + block-quote env
│   ├── packages.tex             <- graphics, tables, math, captions, hyperref, cleveref
│   ├── bibliography.tex         <- biblatex APA 7 + biber backend
│   ├── formatting.tex           <- chapter/section headings, TOC dots, page style
│   └── commands.tex             <- project-specific macros (\plas, \spn{x}, \placeholder, …)
├── frontmatter/
│   ├── titlepage.tex            <- E-title page (typed names, no signatures)
│   ├── abstract.tex
│   ├── dedication.tex
│   ├── acknowledgements.tex
│   └── toc_lists.tex            <- TOC + List of Figures + List of Tables
├── chapters/
│   ├── ch00_introduction.tex    <- General Introduction (review-style)
│   ├── ch01_pgonderi.tex        <- Chapter 1: P. gonderi genome
│   ├── ch02_pcoatneyi.tex       <- Chapter 2: P. coatneyi T2T genome
│   ├── ch03_delimitation.tex    <- Chapter 3: Species delimitation
│   └── ch04_future.tex          <- Chapter 4: Future perspectives / P. cynomolgi
├── backmatter/
│   └── bibliography.tex         <- \printbibliography
├── appendices/
│   └── appendix_a.tex           <- Supplementary figures/tables
├── bib/
│   └── references.bib           <- starter APA-ready bibliography
├── figures/
│   ├── title/                   <- title-page logos, if any
│   ├── ch01/                    <- figures for Chapter 1
│   ├── ch02/                    <- figures for Chapter 2
│   ├── ch03/                    <- figures for Chapter 3
│   └── ch04/                    <- figures for Chapter 4
└── README.md                    <- this file
```

## Temple Handbook compliance (key rules respected)

- **Margins**: left 1.5″, right 1″, top 1″, bottom 1″ (`preamble/geometry.tex`).
- **Spacing**: double-spaced body; single-spaced TOC, lists, bibliography, block quotations (`preamble/spacing.tex`, `preamble/formatting.tex`, `frontmatter/toc_lists.tex`).
- **Pagination**: lower-case Roman (title page counted as `i`, not displayed) through front matter; Arabic from the first page of Chapter 1 (Introduction) onward (`main.tex` calls `\frontmatter@temple` and `\mainmatter@temple`).
- **Page style**: centered page number in footer; no running head (`preamble/formatting.tex`).
- **Headings**: APA-style hierarchy via `titlesec`; major divisions (front-matter elements, chapters, references, appendix chapters) each begin on a new page.
- **TOC / lists**: leader dots + right-aligned page numbers (`tocloft` in `preamble/formatting.tex`).
- **Widows & orphans**: suppressed globally.
- **Bibliography**: APA 7 via `biblatex` + `biber`, hanging indent 0.5″.
- **E-title page**: typed names only (no signatures in the uploaded PDF), per Handbook Appendix E.

## Workflow in Overleaf

1. Upload this whole folder as a new project (zip → drag into Overleaf).
2. Menu → Settings → **Compiler: XeLaTeX** (or LuaLaTeX).
3. Menu → Settings → **Main document: `main.tex`**.
4. First compile will trigger biber; allow two recompiles for cross-references to stabilize.

## Not included in this repository

- The text of the dedication and the acknowledgements. Both files keep their layout
  and compile, with the personal text left out.
- The compiled `main.pdf`.
- Third-party LaTeX packages and fonts.

## Notes on chapter sources

- Chapter 0 (Introduction) synthesizes Escalante, Cepeda, & Pacheco (2022) into a dissertation-style narrative.
- Chapter 1 is based on Cepeda et al. (2024), *Genome Biology and Evolution*.
- Chapter 2 is based on the T2T *P. coatneyi* manuscript (submitted to BMC Microbiology).
- Chapter 3 is based on the species delimitation manuscript (in preparation).
- Chapter 4 presents preliminary results (HDR, MSci, BUSTED-MH for *P. cynomolgi*).
