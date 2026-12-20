# UGBeamer — Local installation and logo configuration

**Release:** v0.4.3 Lite | **Platform:** Windows | **Author:** Michael Kofi Hanson

UGBeamer is an independently developed, unofficial LaTeX Beamer theme. This guide explains how to compile the published release locally and optionally supply institutional branding assets.

## 1. Install the LaTeX environment

1. Download the Windows installer from [MiKTeX](https://miktex.org/download). Install for your user account and enable automatic installation of missing packages (Always/Yes).
2. Open MiKTeX Console, check for updates and install available updates. Internet access is needed for initial downloads and missing packages.
3. Install [TeXstudio](https://www.texstudio.org/) after MiKTeX.
4. In TeXstudio, open **Options → Configure TeXstudio → Build**. Select **PdfLaTeX** as the default compiler, **BibTeX** as the bibliography tool and the internal PDF viewer. Menu wording may vary by version.
5. Optionally open Command Prompt and run `pdflatex --version` and `bibtex --version` to check that the tools are accessible.

## 2. Obtain and compile UGBeamer

Download the [v0.4.3 release ZIP](https://github.com/mkhanson1/UGBeamer/archive/refs/tags/v0.4.3.zip) or the [Zenodo archive](https://doi.org/10.5281/zenodo.25425664). Extract the entire archive to a writable folder, preserving its structure. Open `main.tex` from that folder in TeXstudio, save, then select Build & View (normally F5). Allow MiKTeX to install missing packages.

For a full bibliography build, open Command Prompt in the extracted project directory and run:

```bat
pdflatex -halt-on-error main.tex
bibtex main
pdflatex -halt-on-error main.tex
pdflatex -halt-on-error main.tex
```

Run each command only after the previous one succeeds. BibTeX is needed when the document uses a BibTeX bibliography. Open the resulting `main.pdf`. Once all dependencies are installed, ordinary compilation should work offline; offline operation has not yet been separately tested for this release.

## 3. Optional institutional logos

The theme automatically detects two optional PNG assets. Obtain appropriate permission to use institutional branding; the public source distribution does not supply these images.

```text
UGBeamer-0.4.3/
├── main.tex
├── beamerthemeUG.sty
└── assets/
    ├── README.md
    ├── ug-crest.png       (optional: title-page shield)
    └── ug-wordmark.png    (optional: horizontal footer logo)
```

- Save a genuine PNG of the shield as `assets/ug-crest.png`.
- Save a genuine PNG of the horizontal wordmark as `assets/ug-wordmark.png`.
- Prefer transparent backgrounds and tightly cropped artwork.
- Save and recompile. No theme edits or `\titlegraphic` command are required.

Without the crest, a box labelled Crest is displayed. Without the wordmark, the regular and closing slides display UNIVERSITY OF GHANA text instead. The theme preserves the crest's aspect ratio within a 1.35 cm by 1.58 cm bounding box; the footer wordmark is 2.55 cm wide.

## 4. Troubleshooting on Windows

### Crest remains a placeholder

Windows may hide known file extensions. Adding `.png` to a filename that already has that extension can produce `ug-crest.png.png`.

In Windows 11 File Explorer, select **View → Show → File name extensions**. In Windows 10, use the **View** tab and enable **File name extensions**. Rename the file so it has exactly one `.png` suffix. Apply the same rule to the wordmark. Renaming a JPEG does not convert it into a PNG; use an image editor to export it as PNG if necessary.

This exact filename issue was encountered and resolved during the author's local v0.4.3 test.

If the problem persists, verify that the `assets` folder is beside the actual root `main.tex` being compiled. Add this temporary diagnostic before `\begin{document}`:

```latex
\IfFileExists{assets/ug-crest.png}
  {\typeout{UG LOGO TEST: CREST FOUND}}
  {\typeout{UG LOGO TEST: CREST NOT FOUND}}
```

Compile and search the log for `UG LOGO TEST`. If found but the placeholder persists, check which `beamerthemeUG.sty` is loaded and whether the PDF is current. Remove the diagnostic after testing.

### Other compilation issues

| Symptom | Suggested action |
|---|---|
| Compiler not found | Restart TeXstudio after installing MiKTeX; check compiler configuration and PATH. |
| Missing `.sty` file | Enable automatic package installation or install the missing package in MiKTeX Console. |
| Undefined citations | Run pdfLaTeX, BibTeX, then pdfLaTeX twice. |
| Old PDF remains visible | Check the first compilation error in the log, save and rebuild the correct root document. |
| Overleaf asset not found | Upload the complete assets folder and match filename case exactly. |

## 5. Compilation evidence

### Local Windows build — v0.4.3

![TeXstudio source and compiled UGBeamer presentation](docs/screenshots/texstudio-v043.png)

The screenshot shows the sample title page and presentation outline rendered in TeXstudio. It was captured before the crest filename correction. The author subsequently confirmed successful crest display; a post-correction screenshot has not yet been supplied.

### Overleaf build

The author confirmed successful Overleaf compilation of v0.4.3. A fresh screenshot of that exact release is needed for the public documentation. The earlier development screenshot is retained separately for reference, not as evidence of the final release.

## 6. Source and citation

- [GitHub repository](https://github.com/mkhanson1/UGBeamer)
- [Version-specific DOI](https://doi.org/10.5281/zenodo.25425664)
- [Concept DOI (all versions)](https://doi.org/10.5281/zenodo.25425663)

Hanson, M. K. (2026). *UGBeamer: University of Ghana Beamer presentation theme* (Version 0.4.3) [Computer software]. Zenodo. https://doi.org/10.5281/zenodo.25425664

UGBeamer is unofficial and does not imply endorsement by the University of Ghana.
