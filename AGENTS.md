# AGENTS.md

## What this repo is

Quantum mechanics course materials: exam solutions, study guides, reference textbooks, and supplementary computational notebooks. **No source code, build system, or tests.**

## Structure

- `Bibliografías/` — reference textbooks and solutions manuals (Griffiths, Sakurai, Zettili)
- `Pruebas/` — 2025 exam papers (certamenes) and remedial exams
- `QM II Alfredo/` — QM II materials (Alfredo's course): exam solutions, grading rubrics, formula sheet
- `QM Iván/` — QM I/II materials (Iván's course): modules, complements, exam guides
- `Prueba 2 QMII/` — additional QM II exam materials
- `extra/` — supplementary materials including a Jupyter notebook and Mathematica notebook

## Notebook

- `extra/2 Ecuacion Principal.ipynb` — Schrödinger equation explainer (Python 3.8, numpy, matplotlib). Executable but not part of any build/test pipeline.

## Agent guidance

- This repo has no `package.json`, `pyproject.toml`, `Makefile`, or CI. Do not look for build/test/lint commands — there are none.
- Files are primarily PDFs. Treat them as read-only reference material.
- Directory names contain accented characters (e.g., `Bibliografías`, `QM Iván`). Use glob patterns rather than hardcoding paths when searching.
- The notebook uses Spanish-language commentary. Markdown cells explain quantum mechanics concepts in Spanish.
