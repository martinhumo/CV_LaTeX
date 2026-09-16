# AGENTS.md

## Project

LaTeX CV repository for Juan Martín Hümöller. Two standalone `.tex` files in `Data/` compile to PDFs via `pdflatex` or `latexmk`.

## Structure

- `Data/cv_english.tex` — English CV (source)
- `Data/cv_espanol.tex` — Spanish CV (source)
- `Data/*.pdf` — compiled output (committed to repo)
- `README.md` — landing page with download links

No build system, Makefile, or CI is configured. Each `.tex` file is self-contained (no shared style files or includes).

## Build

```bash
cd Data && pdflatex cv_english.tex
cd Data && pdflatex cv_espanol.tex
```

Or with `latexmk`:

```bash
cd Data && latexmk -pdf cv_english.tex
cd Data && latexmk -pdf cv_espanol.tex
```

## Conventions

- Both CVs use identical structure and packages: `article` class, `babel` (english/spanish), `titlesec`, `enumitem`, `hyperref`, `geometry` (1.5cm L/R, 2cm top/bottom).
- Section formatting: uppercase bold with a horizontal rule.
- Compiled PDFs are committed — always rebuild after editing `.tex` files.
- No separate style class (`.cls`) or style file (`.sty`); all formatting is inline.
