# Microcontroller Engineering Notes

Personal, unofficial revision notes for EEEN20011 Microcontroller Engineering at the University of Manchester, written in LaTeX by Gleb Ivanov.

[Download the latest PDF](https://github.com/gulebi/EEEN20011-Microcontroller-Engineering-Notes/releases/latest/download/Microcontroller-Engineering-Notes.pdf) | [All releases](https://github.com/gulebi/EEEN20011-Microcontroller-Engineering-Notes/releases)

The notes are a work in progress. The PDF includes the lectures enabled in `MCU_Notes.tex` and is updated as new chapters are added. It is not an official course document or a complete replacement for the university's teaching materials.

## Build

Use TeX Live with `latexmk` and `pdflatex`. Run the following commands from the repository root:

```sh
latexmk -cd -pdf -synctex=1 -interaction=nonstopmode -halt-on-error -file-line-error -outdir=. -auxdir=build -emulate-aux-dir MCU_Notes.tex
latexmk -cd -pdf -synctex=1 -interaction=nonstopmode -halt-on-error -file-line-error -outdir=. -auxdir=build -emulate-aux-dir MCU_Notes_A4.tex
```

The first command builds the narrow editing layout. The second builds the A4 publication layout. Both use the same text width. The PDF and SyncTeX file appear alongside the source, with auxiliary files in `build/`.

Individual chapter subfiles can also be compiled separately using LaTeX Workshop and the included VS Code configuration.

## Project structure

- `MCU_Notes.tex`: main document and chapter selection.
- `MCU_Notes_A4.tex`: A4 publication entry point.
- `mcu_notes_styles.sty`: shared formatting and packages.
- `chapters/`: individual lecture subfiles, each with an `assets/` directory for supporting figures and files.
- `scripts/` and `tests/`: release helper and automated publication tests.

Local course materials, private revision progress and generated build files are excluded from Git. Only include original or authorised supporting material in the published notes.

## Publication

GitHub Actions runs the publication tests, compiles the A4 PDF and publishes a versioned GitHub Release whenever `main` is updated. The workflow can also be run manually. Each release contains `Microcontroller-Engineering-Notes.pdf` and `notes-release.json`, which allows the website to identify and verify the published PDF. Previous releases remain available.
