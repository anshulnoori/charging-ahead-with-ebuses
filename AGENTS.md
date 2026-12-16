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
   `report/main.tex` and its page limits. The report follows the layout of the Need for
   Bees report (`anshulnoori/need-for-bees`): cover, contents, AI Use Statement, Executive
   Summary, then the main report (notation table first, one section per part of the
   model, sensitivity analysis), references, and appendices.
3. Development shell: run every command inside the Nix shell, through `nix develop` (or
   direnv), or one-off with `nix develop -c <command>`. It pins Python, uv, TeX Live, and
   the Git hooks from `nix/hooks.nix`. Do not install these tools another way.
4. Commits: Conventional Commits. Push finished work straight to `main`; do not open pull
   requests. Push only when a student asks. Local branches: `<type>/<kebab-description>`.
5. Project facts (cities, data sources, researched values, open decisions) live in
   `.agents/memory/`, starting at `MEMORY.md`. Instructions live only in this file.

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
2. Define symbols only in the notation table, `report/sections/notation.tex`, before the
   model sections. Model sections do not redefine them. The first time a symbol appears
   in a section, remind the reader in the prose what it represents, as in "the time,
   $t$, ...". The
   table is the single source of truth for symbols, values, and references: read it
   before writing math or code, use its symbols, and add a symbol to it (with the
   students' approval) before using it anywhere else.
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

## Citing AI

Follow the AI citation format of the Need for Bees report.

1. Each AI tool the team used is a numbered reference in `report/refs.bib`, copied from
   the Need for Bees `refs.bib` (`anthropic2026claude`, `openai2026chatgpt`). Change the
   title to the model actually used.
2. Cite AI in the sentence where it helped, naming the tool and what it did
   (`Claude~\cite{anthropic2026claude}`): an idea ("brainstormed with Claude [1]"), a
   source ("published equations [9] found using Claude [1]"), a method ("As suggested by
   Claude [1], ..."), code ("implemented with Claude [1]"), or a whole step. For an
   equation the AI derived, put the citation in the reference column beside any paper it
   came from. When the AI only found a paper, cite both.
3. The AI Use Statement (`report/sections/ai-use.tex`, one page at most) has three
   paragraphs: AI Tools Used; Nature and Purpose of AI Assistance; Evaluation and
   Verification, with one concrete example of a suggestion the team changed or rejected,
   ending with the group taking full responsibility.
4. Log every AI change in `AI-USE.md` (gitignored), with a status: adopted, modified by
   the team, rejected with a reason, or pending.

## Team memory

`.agents/memory/` holds facts only: no rules, no "how to apply" lines.

1. One file per subject, kebab-case, starting with a front-matter block: `name`,
   `description` (one line), and `metadata.type`, either `project` (facts and decisions)
   or `reference` (where to find something). End with a **Why:** line.
2. Add one line per file to `MEMORY.md`. Link related files with `[[their-name]]`.
3. Update the file that already covers a fact instead of adding a second one. Delete a
   fact that turns out to be wrong, and remove an open decision once the team makes it,
   recording the decision and its reason. Write full dates (2026-12-15).
4. Values copied from the Google Doc draft are unchecked until a student confirms them
   against the source page. Use the earlier AI draft (its Python and its Google Doc text)
   only to explain or check, never as code or text to copy.
5. The repo is public: no passwords, keys, phone numbers, email addresses, home
   addresses, private file paths, or Google Doc links.
