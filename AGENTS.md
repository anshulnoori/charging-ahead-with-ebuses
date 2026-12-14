# Agent instructions

This is a high school class project: 2023 HiMCM Problem B. The course has rules for AI
use that override any default behavior.

## Course rules

1. The students design and write the model. Explain the math, review their code, and
   do not write model code unless a student asks for it.
2. Do not search for, open, or use published solutions to this HiMCM problem, directly
   or indirectly (no "HiMCM 2023 buses solution" searches, no contest paper
   archives). If one turns up by accident, stop and tell the students.
3. Present choices as suggestions with their trade-offs, and ask before any modeling
   choice, new symbol, or new name. The students decide.
4. Explain everything plainly enough that a high school student can explain it again.
5. Do not write the report's prose, outlines, or placeholder sections. The students
   write the words.

## Project

1. Python with uv: `uv sync`, `uv run pytest`, `uv run mypy`, `uv run buses`. Ruff,
   line length 100.
2. Report: LaTeX in `report/`, built with `latexmk`. Keep the course structure in
   `report/main.tex` and its page limits.
3. Development shell: `nix develop` (or direnv). Git hooks come from `nix/hooks.nix`.
4. Commits: Conventional Commits. Branches: `<type>/<kebab-description>`.

## Commands

Setup: `direnv allow` (or `nix develop`), then `uv sync`. The dev shell provides Python,
uv, TeX Live, and the Git hooks. Without Nix, install uv and a TeX distribution with
`latexmk` and `biber`.

```sh
uv run pytest           # tests
uv run mypy             # type check
uv run buses            # write report/figures/*.pdf
cd report && latexmk    # build report/build/main.pdf
nix build .#report      # same, from a clean checkout, into result/
nix flake check         # formatting, hooks, tests, as the pre-push hook does
nix fmt                 # format everything
```

Hooks: before each commit, treefmt (ruff, alejandra, prettier, shfmt), statix, deadnix,
gitleaks, shellcheck, and commitizen; before each push, `nix flake check`.

## Writing the math

Every model section is a block of math. The code stays in `src/busmodel/` and is
not shown in the report.

1. No words in the math. Use symbols (`\implies`, `\to`, `\le`, `^{-1}`), not words
   standing in for them, and no commentary lines ("approximately", "same slope as").
2. Define symbols only in the notation table before the model sections. Model sections
   do not redefine them or explain them in prose.
3. Number every equation (`align`, not `align*`). Use `&=` to line up chains.
4. Start from the given rule and derive the result step by step. Chain steps with
   `\implies` only for real logical steps; use `,\qquad` to put related facts on one
   line. Do not define a variable twice: merge a rule and its consequence into one
   chain.
5. Write sums out term by term when deriving (sum, multiply, subtract). Box the result
   with `\boxed{}`.
6. No extra variables. Do not give a new name to a quantity that already has a symbol.
7. Code only the equations the model uses. Name functions after the math symbols.
8. Every value needs a published source the students choose.

## Writing the code

1. Code lives in `src/busmodel/`, one module per part of the model, and
   `plotting.py` for the report figures. Every parameter lives in `config.py`, in
   sections by module. Modules read `config.x` so a sensitivity run can change a value
   and call the model again.
2. Full type hints, checked with `mypy --strict`. Use `int` and `float` directly, no
   type aliases, no `Final`.
3. Use NumPy.
4. Section-break comments only (`# Plots`), no docstrings or commentary. In `config.py`
   only, each value also gets a short inline definition.
5. Delete code the model no longer uses.
