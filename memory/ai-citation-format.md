---
name: ai-citation-format
description: How to cite AI in the report — follow the Need for Bees report (anshulnoori/need-for-bees): AI tools as numbered references, cited in the sentence where they helped
metadata:
  type: feedback
---

Decided 2026-12-16: AI citations follow the format of the earlier MAT690 report "The Need for
Bees" (2022 HiMCM Problem A, repo `anshulnoori/need-for-bees`). Our `report/` template uses the
same setup: biblatex `numeric-comp`, `sorting=none`, so references are numbered in the order
they are first cited.

**1. Each AI tool is a reference in `report/refs.bib`**, copied from the Bees report:

```bibtex
@software{anthropic2026claude,
  author       = {{Anthropic}},
  title        = {Claude Opus 5.5},
  year         = {2026},
  organization = {Anthropic},
  url          = {https://www.anthropic.com/claude},
  note         = {Large language model},
}

@software{openai2026chatgpt,
  author       = {{OpenAI}},
  title        = {ChatGPT, GPT-6.2 Sol},
  year         = {2026},
  organization = {OpenAI},
  url          = {https://chatgpt.com},
  note         = {Large language model},
}
```

Change the title to the model the team actually used, and add only the tools the team used.

**2. In-text citations go where the AI helped.** Name the tool, say what it did, and cite it
like any other source (`Claude~\cite{anthropic2026claude}` gives "Claude [1]"). The Bees
report's patterns:

- an idea: "This approach was brainstormed with Claude [1]."
- a source: "published equations [9] found using Claude [1]"
- a method choice: "As suggested by Claude [1], we use an S-curve…"
- code: "a discrete Fourier transform, implemented with Claude [1]"
- a whole step: "Claude was used to consider options for how to run the sensitivity analysis
  as well as write the code for the analysis itself and the graphs [1]."
- an equation the AI derived: put `[1]` in the source column next to the equation, beside any
  paper it came from.

When the AI only found a paper, cite both: the paper for the fact, and the AI for finding it.

**3. The AI Use Statement** (`report/sections/ai-use.tex`, one page at most) has three
paragraphs, as in the Bees report:

- *AI Tools Used:* which tools, each cited, and in one sentence what they were used for.
- *Nature and Purpose of AI Assistance:* sources, parameter suggestions, modeling options,
  code, and turning dictated explanations into sentences, whichever apply.
- *Evaluation and Verification:* how the team checked the AI's work (tests, hand
  calculations, opening the sources). Give one concrete example of a suggestion the team
  changed or rejected, and end by saying the group takes full responsibility.

**Why:** the teacher's biggest deduction last time was missing in-text AI citations (see
[[teacher-report-rules]]). The Bees report shows a format this teacher has already seen.
**How to apply:** every AI-log entry marked adopted or modified (see [[team-workflow-rules]])
needs an in-text citation at the spot in the report where that work appears. Per `AGENTS.md`,
the students write these sentences; an assistant can point out where a citation is missing.
