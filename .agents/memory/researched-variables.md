---
name: researched-variables
description: Every variable researched so far, with its value, range, unit, and source, split into values checked against the source page and values copied from the Google Doc draft
metadata:
  type: reference
---

**Checked against the source** (as of 2026-12-16):

| Quantity                                         | Value                         | Unit         | Source and location                                                                                                                                          |
| ------------------------------------------------ | ----------------------------- | ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Chattanooga MSA population                       | 582,536 (2023), 594,530 (2025) | people       | US Census Bureau, CBSA-MET-EST2025-POP, CBSA 16860. City proper is 194,144, under the 500,000 minimum, so use the MSA.                                         |
| CARTA active buses (vehicle type "Bus")          | 65: 38 diesel, 24 electric, 3 diesel hybrid | buses | FTA NTD 2025 Revenue Vehicle Inventory, data.transportation.gov dataset ifzt-j53d, NTD ID 40001. 13 of the 24 electric buses are 22-ft shuttles. 11 gasoline cutaways are not buses. |
| Battery manufacturing, LFP, 324 kWh              | 11,038.8 (34 per kWh)         | kg CO2e      | Zhao, PhD thesis, UTS, 2022, PDF pp. 81 and 85 (open access)                                                                                                 |
| Bus production, virgin materials                 | diesel 37,458.7, electric 50,297.3 | kg CO2e | Zhao thesis, Figure 17, PDF p. 81. Recycled materials: 23,697.5 and 37,387.1. Assembly, maintenance, transport, and disposal are separate phases.             |
| Battery manufacturing, EU market mix             | 58 (2021), 37 (2030)          | kg CO2e/kWh  | ICCT 2023, corrected Aug 2024 PDF (Lifecycle-assessment-EU-HDVs_final2.pdf), Table 4, printed p. 7                                                          |
| Glider and powertrain manufacturing              | 3.2 (2021), 2.9 (2030)        | t CO2e per t | ICCT 2023 corrected PDF, Table 4. The original 2023 PDF said 6.6 and 5.6.                                                                                    |
| Lifetime GHG saving, battery-electric vs diesel  | 65 to 77                      | %            | ICCT 2023 corrected PDF, EU grid average. The original PDF and ICCT's web page say 63%.                                                                      |
| Grid factor where electric beats diesel          | up to 750                     | g CO2e/kWh   | Nordelöf et al. 2019, Transportation Research Part D, doi:10.1016/j.trd.2019.08.019 (open access)                                                            |
| French grid intensity, 2025                      | 19.6 direct, 29.0 life cycle  | g CO2e/kWh   | RTE, Bilan électrique 2025 (2024: 21.7 and 30.2). Kept for reference; the team chose US cities.                                                               |

Battery manufacturing values disagree (34, 58, and the draft's 74 kg CO2e/kWh), so battery
manufacturing is a candidate for the sensitivity analysis.

**Copied from the Google Doc draft, not yet checked.** Bracketed numbers are the draft's
reference numbers; the draft has no reference list yet.

| Symbol in draft | Meaning                                                    | Value   | Range tested     | Unit              | Draft source    |
| --------------- | ---------------------------------------------------------- | ------- | ---------------- | ----------------- | --------------- |
| EFdiesel        | CO2 from burning one gallon of diesel                      | 10.21   | —                | kg CO2/gal        | [7]             |
| EFCNG           | CO2 from one gasoline-gallon equivalent of CNG             | 6.727   | —                | kg CO2/GGE        | [7, 8]          |
| uCNG            | NTD CNG unit: 1.0 = GGE, 1.13 = DGE                         | 1       | 1 to 1.13        | GGE per NTD gal   | [21, 22]        |
| hdiesel         | methane and nitrous oxide from a diesel bus                | 11.69   | —                | g CO2e/mi         | [7]             |
| hCNG            | methane and nitrous oxide from a CNG bus                   | 80.64   | —                | g CO2e/mi         | [7]             |
| dg              | yearly drop in grid CO2 per kWh                            | 0       | 0 to 0.05        | per year          | modeling choice |
| B               | battery size of a 40-ft electric bus                       | 490     | 440 to 686       | kWh               | [18, 13]        |
| β               | CO2 from making one kWh of battery (cell level, NMC811)    | 74      | 59 to 115        | kg CO2e/kWh       | [17]            |
| NOxdiesel       | NOx from a diesel bus                                      | 0.377   | —                | g/mi              | [9]             |
| NOxCNG          | NOx from a CNG bus (new 2022–24 engines 0.108)             | 0.48    | 0.108 to 0.48    | g/mi              | [9]             |
| PMdiesel        | PM2.5 from a diesel bus (exhaust 0.007, brake wear 0.038)  | 0.045   | —                | g/mi              | [9]             |
| PMCNG           | PM2.5 from a CNG bus (brake wear 0.038)                    | 0.038   | —                | g/mi              | [9]             |
| PMe             | PM2.5 from an electric bus (brake wear only)               | 0.019   | —                | g/mi              | [9]             |
| e               | electricity a 40-ft electric bus uses per mile             | 2       | 1.9 to 2.15      | kWh/mi            | [14]            |
| s               | fuel a diesel hybrid saves compared with a diesel bus      | 0.22    | 0 to 0.27        | fraction          | [16] estimate   |
| σ               | usable share of the battery                                | 0.8     | 0.7 to 0.9       | fraction          | [13]            |
| λcold           | range lost at 30 °F colder than ideal                      | 0.33    | 0.21 to 0.33     | fraction          | [13]            |
| λhot            | range lost at 30 °F hotter than ideal                      | 0.2     | 0 to 0.2         | fraction          | [13]            |
| Pdiesel         | price of a new 40-ft diesel bus                            | 473,410 | 473,410 to 591,000 | $               | [11, 12]        |
| Phybrid         | price of a new 40-ft diesel-hybrid bus                     | 716,183 | 716,183 to 890,000 | $               | [11, 12]        |
| PCNG            | price of a new 40-ft CNG bus                               | 522,681 | 522,681 to 657,000 | $               | [11, 12]        |
| Pe              | price of a new 40-ft battery-electric bus                  | 923,367 | 923,367 to 1,200,000 | $             | [11, 10]        |
| Cch             | one depot charger, bought and installed                    | 67,050  | 67,050 to 128,000 | $                | [15, 25]        |
| Cdepot          | depot electrical upgrades per electric bus                 | 35,000  | —                | $ per e-bus       | [10]            |
| bch             | electric buses per depot charger                           | 1       | 1 to 2           | buses             | [25]            |
| cb              | battery replacement cost                                   | 567     | 200 to 567       | $/kWh             | [10, 26] estimate |
| Lb              | battery life                                               | 12      | 7 to 12          | years             | [15]            |
| Δdiesel         | extra maintenance of an electric bus over a diesel bus     | 0.2     | -0.3 to 0.5      | $/mi              | [10, 14]        |
| ΔCNG            | extra maintenance of an electric bus over a CNG bus        | 0.4     | -0.1 to 0.7      | $/mi              | [10, 14]        |
| r               | real discount rate                                         | 0.02    | 0.011 to 0.07    | per year          | [20]            |
| f               | share of transition costs paid by outside funding          | 0       | 0 to 0.5         | fraction          | [1]             |

**Why:** one list of every value the team has researched, so the model's `config.py` and the
report's notation table can draw from it.
