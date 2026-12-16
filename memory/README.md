# Shared team memory

Facts, decisions, and working rules that any teammate's AI assistant should know about this
project. `AGENTS.md` sets the course rules; this folder holds project context. If the two ever
disagree, `AGENTS.md` wins.

Start with [`MEMORY.md`](MEMORY.md), the index.

## How to add a memory

1. Make one file per fact, named in kebab case, for example `memory/salt-lake-grid-decision.md`.
2. Start it with this header:

   ```markdown
   ---
   name: salt-lake-grid-decision
   description: One line that says what this memory is about
   metadata:
     type: project
   ---
   ```

   Use one of these types: `project` (facts and decisions), `feedback` (rules for how to work),
   or `reference` (where to find something).

3. Write the fact. For `project` and `feedback` memories, add a **Why:** line and a **How to
   apply:** line. Link related memories with `[[their-name]]`.
4. Add one line for it to `MEMORY.md`.
5. Update a file that already covers the fact instead of adding a second one, and delete a
   memory that turns out to be wrong. Write full dates (2026-12-15), not "yesterday".

## Keep out

This repo is public. Do not add passwords, API keys, phone numbers, email addresses, home
addresses, private file paths, or Google Doc links.
