---
name: team-workflow-rules
description: How the team wants AI assistants to work on group tasks — approve before building, per-person tasks without deadlines, logging AI use
metadata:
  type: feedback
---

- **Approve before building.** An assistant proposes a list of features or changes, and nothing
  gets built until the team approves it.
- **No invented deadlines.** Group to-do lists say what each person does, with no times or
  day-by-day schedules. The official due date can be stated as a fact.
- **Log every AI use**, with the prompt, what came back, and a status (adopted, modified by
  team, rejected with a reason, or pending). The team keeps this log in `AI-USE.md`, which is
  gitignored.
- **No placeholders passed off as data.** A made-up or guessed value is labeled as one, never
  presented as sourced.
- **Ask before pushing or posting** anything to this public repo or the shared Google Doc.

**Why:** these came from team feedback during the previous MAT690 project (2026-12) and from
the teacher's rules in [[teacher-report-rules]].
**How to apply:** follow them alongside `AGENTS.md`, which wins if they conflict.
