# Microcontroller Engineering Notes

## Purpose

Personal exam revision notes for EEEN20011 Microcontroller Engineering, University of Manchester. Prioritise understanding and independent recall, not a polished document for publication. Follow the Damage Control study plan; flag distractions and overlong detours.

## Structure

- `MCU_Notes.tex`: main document, narrow editing layout.
- `MCU_Notes_A4.tex`: A4 publication entry point.
- `mcu_notes_styles.sty`: shared layout and packages; preserve the established formatting.
- `chapters/NN-topic/NN-topic.tex`: one standalone subfile per lecture, numbered 1–21. Enable chapters in the master as notes are completed.
- `chapters/NN-topic/assets/`: images, diagrams and other supporting assets specific to that chapter. Store publication assets here and reference them relative to the chapter using `\subfix{assets/...}`. Only publish assets that are original or whose reuse is permitted.
- `material/`: optional local source references, excluded from Git. Source lecture PDFs are already available under the parent course folder.
- `NOTES.md`: private revision progress, excluded from Git.
- LaTeX Workshop controls generated files. PDF and SyncTeX output must be alongside the corresponding `.tex` source. Auxiliary files belong in its `build` subdirectory.

## Study method

1. Use the current official lecture learning outcomes as a checklist. Study slides, and use videos or authorised transcripts where understanding is incomplete.
2. Ask for concise explanations and confirm comprehension before finalising notes.
3. Record definitions, principles, relevant assumptions, formulae, useful diagrams, short code examples and common mistakes. Do not paraphrase every slide or reproduce protected course text.
4. Test knowledge without notes using past papers, tutorial exercises and formative quizzes, then repair genuine knowledge gaps. Do not count reading a solution as independent mastery.
5. Cover current course content, including advanced embedded communications; do not prioritise obsolete material in old papers. Refer to Damage Control/Microcontroller Exam Scope.md for the current scope.
6. Keep English notes in UK English, with precise terminology. Match the existing Signals and Systems formatting, including numbered chapters, sections and subsections, concise prose, equations using LaTeX, and minimal manual spacing. Use diagrams where they actually improve understanding.
7. Use the same style for all chapters. Do not claim mastery or completion without evidence. Prefer the student's LaTeX Workshop automatic build for normal edits. If manual compilation is needed, follow the current `.vscode/settings.json` recipe exactly as described below.
8. Avoid unnecessary infrastructure work during exam preparation. The GitHub remote is configured and updates to `main` trigger automatic PDF publication. Do not commit or push without the student's explicit request.
9. Avoid semicolons in explanatory prose. Use separate short sentences or simple conjunctions instead. Preserve semicolons required by LaTeX, TikZ, C++ or other code syntax.
10. Italicise example phrases introduced by `e.g.` using `\textit{e.g. example}`, including examples within diagrams.

## Build workflow

- Do not run a separate build after every minor edit. LaTeX Workshop automatically builds on save.
- For a necessary manual syntax/build check, first read the current `.vscode/settings.json` and use its configured recipe with the same arguments and resolved paths. The current recipe uses `latexmk -cd -synctex=1 -interaction=nonstopmode -halt-on-error -file-line-error -pdf -outdir=%OUTDIR% -auxdir=%AUXDIR% -emulate-aux-dir %DOC%`.
- Resolve `%OUTDIR%` to the directory containing the target `.tex` file and `%AUXDIR%` to that directory's `build` subdirectory. Resolve `%DOC%` to the target source file. Preserve PDF and `.synctex.gz` beside the source, not in `build`.
- Do not use an alternative recipe such as `-outdir=build`, or change VS Code settings, output locations or generated file conventions without explicit permission. If the configured recipe cannot be reproduced, skip the manual build and tell the student.

## Revision-note structure

- Start each chapter with the official Learning Outcomes, retaining their original short formulations without unnecessary paraphrasing. End each chapter with independent self-assessment questions covering those outcomes.
- Organise substantive topics into numbered sections. Prefer bold inline terms and short definitions in a single list for related concepts. Use paragraphs or subsections where a mechanism needs a fuller explanation, rather than creating a subsection for every simple term.
- Follow the student's revised Lecture 1 as the reference for tone and density. Retain precise terminology, distinctions, mechanisms, key conditions and relevant consequences (e.g. resource constraints requiring optimisation). Remove repetition, historical background and generic examples only when they add no useful understanding.
- Check every Learning Outcome and substantive source topic before shortening. Do not omit information solely to make the text shorter. Preserve explanations needed to reconstruct understanding or answer an exam question, especially for complex topics. Use concise, natural sentences and avoid awkward parenthetical interruptions.
- Treat substantive terms emphasised in the lecture slides as a terminology checklist, even when they are not named in the Learning Outcomes. Check Combined Notes and earlier chapters before adding detail. Define a term where it is first needed, introduce only the necessary basics of topics covered later, and integrate definitions naturally into existing paragraphs, lists or tables rather than inserting isolated entries.
- Use compact comparison tables, labelled diagrams and equations where they communicate information more efficiently than prose. When a diagram represents an architecture or process, show the important interactions and directions rather than only listing components. Retain a short example when it demonstrates an otherwise unclear concept.
- Use `Chapter~N` when referring to an entire chapter and `Section~N.M` (or a more specific section number) when referring to a numbered section or subsection.
- Use the shared `L{width}` column type for fixed-width text columns in tables. It wraps text with a flush left and ragged right edge. Keep `l`, `c` and `r` for natural-width columns where appropriate, rather than repeating alignment modifiers.
- When revising existing chapter content, retain every replaced heading, paragraph, list, table, question and code example in LaTeX comments immediately next to its replacement. Label the original OLD VERSION and the replacement CURRENT VERSION so the student can compare or restore it.
- Write notes for personal revision, not as a complete textbook. Review the chapter with the student, then correct any gaps revealed by independent questions. Avoid repeatedly polishing formatting instead of studying.
