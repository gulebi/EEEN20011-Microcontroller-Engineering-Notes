# Microcontroller Engineering Notes

Personal LaTeX revision notes for EEEN20011 at the University of Manchester, by Gleb Ivanov.

## Build

Use TeX Live with latexmk and pdflatex. Individual chapters can also be compiled separately.

```sh
latexmk -pdf MCU_Notes.tex
latexmk -pdf MCU_Notes_A4.tex
```

The first build is the narrow editing layout; the second is A4 with the same text width. Each numbered lecture has its own subfile. Only enable a chapter in the main document when it contains study notes.

Official course materials remain in the parent course folder. Do not copy or publish course PDFs, transcripts or exam answer files in this repository.

## Revision workflow

Read the lecture learning outcomes, study and explain the material, write concise personal notes, then independently attempt questions and correct gaps. Lecture 21 contains revision guidance and tutorial examples. See the Damage Control plan and Microcontroller Study Sources for details.

## Publication (for later)

The adapted GitHub Actions workflow and release helper are included for future use. No remote repository has been created or configured. After examinations, if publication is wanted, use dev for work and merge into main; the workflow builds and packages the A4 PDF on main. Do not create a repository or publish during revision unless explicitly requested.
