# AGENTS.md

## What this repo is

Quantum mechanics study repository (Licenciatura en Física). Contains PDF bibliographies, exam solutions, reference notes, and a few code files for visualization. **No build system, no tests, no lint, no CI.**

## Directory layout

| Directory | Contents |
|---|---|
| `Bibliografías/` | Reference textbooks (PDFs): Griffiths, Zettili, Sakurai |
| `QM I/` | First course material (completed): exams, solutions, modules |
| `QM II/` | Second course material (in progress): exams, solutions |
| `extra/` | Cross-course support: forms, summaries, Jupyter notebook, Mathematica notebook |

## Conventions

- **Language:** Spanish throughout (README, folder names, documents).
- **Notation:** Dirac (bra-ket), operators with hat (Ĥ, p̂, x̂).
- **Units:** SI or natural (ℏ = 1) — check per document.
- **Bibliography hierarchy:** Griffiths/Zettili for intro concepts, Sakurai for advanced formalism.

## Code files

Only two code files exist, both in `extra/`:
- `extra/2 Ecuacion Principal.ipynb` — Jupyter notebook
- `extra/1z Matrices para Cuantica.nb` — Mathematica notebook

No Python scripts, no LaTeX source, no buildable code.

## Tips for agents

- Do not expect package managers, dependency files, or test suites.
- PDFs are the primary content; tools that read PDFs are relevant.
- Folder names use accented characters (`Bibliografías`, `Módulo`).
