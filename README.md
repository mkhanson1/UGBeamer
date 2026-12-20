# UGBeamer

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25425663.svg)](https://doi.org/10.5281/zenodo.25425663)
![Version](https://img.shields.io/badge/version-0.4.3-blue)
[![License](https://img.shields.io/badge/license-LPPL_1.3c-green)](https://www.latex-project.org/lppl/)
![LaTeX](https://img.shields.io/badge/LaTeX-Beamer-008080)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0005--8548--583X-A6CE39)](https://orcid.org/0009-0005-8548-583X)

An independently developed, unofficial LaTeX Beamer theme inspired by the University of Ghana institutional PowerPoint presentation design.

**Maintainer:** Michael Kofi Hanson | **Version:** 0.4.3 Lite

## Quick start
Download the repository ZIP, upload it as a new Overleaf project, select `main.tex` and compile with pdfLaTeX. The original branded Lite edition was successfully tested by the maintainer on Overleaf Free; the public asset-free edition has also passed a local pdfLaTeX and BibTeX build (12 slides, resolved citation and bibliography). The public edition has not yet been tested on Overleaf Free.

For desktop LaTeX, install TeX Live or MiKTeX with Beamer, TikZ, Latin Modern, booktabs and natbib. Run `latexmk -pdf main.tex`, or run pdfLaTeX, BibTeX on `main`, then pdfLaTeX twice.

Edit title, subtitle, author, institute, department and date in `main.tex`. Use `\UGclosing` for the closing frame. The demonstration includes 12 slides, equations, columns, a table, a graph and author–year citations. Numerical examples are fictional. Add references in `references.bib`. To customise fonts, change the font packages in the preamble after loading the theme; check slide layout after changes.

## Local installation (Windows)

UGBeamer v0.4.3 Lite has been successfully compiled locally using MiKTeX and TeXstudio, as well as on Overleaf.

For detailed instructions on installing LaTeX, configuring TeXstudio, compiling presentations, adding institutional logos and resolving common compilation issues, see the [Local Installation and Configuration Guide](LOCAL_INSTALLATION.md).

**Windows users:** Enable file name extensions in File Explorer to avoid accidental double extensions such as `ug-crest.png.png`.

The institutional logo files should be named exactly:

- `assets/ug-crest.png`
- `assets/ug-wordmark.png`

UGBeamer automatically detects these assets without requiring modifications to the theme source code.

## Branding and attribution
The institutional PowerPoint design is the visual reference. University crest and wordmark are not distributed here and are not covered by the code licence. Authorised users may place their own approved `ug-crest.png` and `ug-wordmark.png` in `assets/`. The theme compiles with text placeholders when those files are absent. No endorsement by the University of Ghana is claimed.

## Citation and contributions
The v0.4.3 release is intended for Zenodo archival. A DOI will be added after registration is verified.
Use GitHub's Cite this repository feature or the metadata in `CITATION.cff`. Report reproducible issues with your compiler, minimal example and log. Contributions should preserve the lightweight default and respect institutional asset rights.

## Licence
Source code and example files: LPPL 1.3c or later. See LICENSE. Third-party packages and institutional marks retain their own terms.
