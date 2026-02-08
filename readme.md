# ICEM2026 LaTeX Template

A concise, anonymized IEEEtran-based template for ICEM2026 submissions. It also serves as a clean starting point for other IEEE conference papers.

## What's Included

- A minimal `main.tex` wired to all sections, figures, and bib files.
- Pre-filled placeholders for abstract, introduction, sections, conclusion, and biographies.
- Example figures in each folder to verify compilation and layout.

## Quick Start

1. Edit the section files in `Sections/`.
2. Replace placeholder figures in `Figures/`.
3. Add references to the bib files in `Bibs/`.

## Build

Use your preferred LaTeX workflow. A typical sequence:

```bash
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

## VS Code Integration
Highly recommended if you want AI-assisted editing; local models can be used for private work.
Editor settings live in `.vscode/settings.json`.

## Diff (Optional)

```bash
latexdiff tia.tex main.tex > diff.tex
```
## Notes

- The template is anonymized for blind review by default.
- The bibliography uses `IEEEtran` style and loads all bib files in `Bibs/`.

## License

This template follows the IEEEtran class usage guidelines.