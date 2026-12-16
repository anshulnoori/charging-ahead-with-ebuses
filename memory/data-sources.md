---
name: data-sources
description: Public data used so far — NTD 2025 agency IDs and fleet counts, and EPA eGRID2023 grid emission factors and power mixes for the three cities
metadata:
  type: reference
---

**FTA National Transit Database (NTD), 2025 release**, on data.transportation.gov (Socrata
datasets ifzt-j53d, 74ek-quhs, f432-ajba, 4ucy-dac3).

| City            | Agency   | NTD ID | Buses                                       |
| --------------- | -------- | ------ | ------------------------------------------- |
| Chattanooga, TN | CARTA    | 40001  | 65 (38 diesel, 24 electric, 3 hybrid)       |
| Salt Lake City  | UTA      | 80001  | 436 (315 diesel, 83 CNG, 38 electric)       |
| Los Angeles     | LA Metro | 90154  | about 2,000, mostly CNG                     |

Toledo (TARTA, NTD ID 50022) was dropped on 2026-12-15.

**EPA eGRID2023** (CO2 output rate in lb per MWh, plus grid loss):

| Grid                                    | lb CO2 / MWh | Loss | Power mix                                                                            |
| --------------------------------------- | ------------ | ---- | ------------------------------------------------------------------------------------ |
| TVA, subregion SRTV (Chattanooga)       | 903.3        | 4.2% | coal 28.2, gas 29.8, nuclear 32.8, hydro 7.6, wind 0.0, solar 0.8, other 0.8         |
| WECC Northwest, NWPP (Salt Lake City)   | 635.3        | 4.1% | coal 16.4, gas 24.8, nuclear 3.1, hydro 38.7, wind 11.6, solar 3.1, other 2.3        |
| Utah state only (what-if for SLC)       | 1,421.2      | —    | coal 45.4, gas 36.1, hydro 2.3, wind 2.1, solar 12.0, other 2.1                      |
| CAMX (Los Angeles)                      | 430.0        | —    | not pulled yet                                                                       |

Mix values are percentages of generation.

**Why:** these are the values the earlier draft used, and each one has a published source.
**How to apply:** per `AGENTS.md`, the students choose which values go into the model. Cite the
dataset in `report/refs.bib` when a value is used. See [[open-decisions]] for numbers that still
need checking.
