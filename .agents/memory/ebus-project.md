---
name: ebus-project
description: Overview of the MAT690 group project (HiMCM 2023 Problem B, "Charging Ahead with E-buses"), the chosen cities, and the status of the earlier AI-built draft
metadata:
  type: project
---

MAT690 group project started 2026-12-14: HiMCM 2023 Problem B, "Charging Ahead with E-buses".
The team considered Problem A (dandelions) and picked Problem B. That is why the repo was first
named `dandelions`.

- **Cities (as of 2026-12-16):** main city **Chattanooga** (CARTA, TVA grid), compared with
  **Salt Lake City** (UTA). The third city for Q3 is undecided; Los Angeles appears only in
  Han's earlier notes and was not chosen. Toledo was the first main
  city, and Salt Lake City was the main city for a short time; both were dropped. Reno and
  Jacksonville were considered and dropped. See [[data-sources]] for fleet numbers.
- **Report:** the group Google Doc "Math Modeling: 2023 Buses". Its tabs are Main Document,
  "E-Bus Plan (Claude)" (city choices and the five-person roles), "Part 1 Redesign Proposal
  (Claude)" (waiting on team decisions), and "Public Data (Claude)". The final report is
  LaTeX in `report/`, per `AGENTS.md`.
- **Part 1 idea from the team:** two emissions-over-time models, one with bus replacement and
  one without. Each includes manufacturing emissions for diesel and electric buses and the
  grid's power mix. The final graph is the difference between the two, with one curve per
  replacement rate. The open choices are listed in [[open-decisions]].
- **Earlier AI draft (before `AGENTS.md`):** on 2026-12-14 and 15, Claude built a draft
  Python model outside this repo (CO2 per bus, cost of ownership with 0–50% outside funding,
  and a bus-retirement roadmap to 2033). It also wrote draft text in the Google Doc's Main
  Document tab. That draft was never pushed here.

**Why:** teammates' assistants need the same starting facts and need to know which earlier
work was AI-written.
