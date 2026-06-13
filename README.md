# AFL Crowds — Tableau Dashboard

**An interactive Tableau exploration of Australian Football League crowd attendance — by season, venue, and team.**

🔗 **[View on Tableau Public →](https://public.tableau.com/app/profile/tuan.ngoc.chu/viz/Dashboard1_17762158230550/Dashboard3)**
<!-- Publish the .twbx to Tableau Public (free), then paste the view link above. -->

[![AFL Crowds dashboard](docs/preview.png)](https://public.tableau.com/app/profile/tuan.ngoc.chu/viz/Dashboard1_17762158230550/Dashboard3)
<!-- Add a screenshot of the dashboard at docs/preview.png. The image links to the live Tableau view. -->

---

## Problem

How have AFL crowds changed over time, and what explains the differences between venues and seasons? This dashboard lets a reader explore attendance interactively rather than reading it off a static table — and puts crowd numbers in context against Australia's growing population.

## Data sources

| Source | What it provides |
|---|---|
| `data/afl_crowd.xlsx` | AFL crowd / attendance figures |
| `data/attendances_by_venue_since_1997_excl_20_21.csv` | Attendance by venue, 1997 onward (COVID years 2020–21 excluded) |
| `data/afl_group_2013_2022.xlsx` | AFL grouping data, 2013–2022 |
| `data/Australian Population.xlsx` | Population, for per-capita / context comparison |
| `data/archive/` (`games.csv`, `players.csv`, `stats.csv`) | Supporting match, player, and stats data |

## What I did

- Combined multiple AFL and population sources into a single Tableau workbook.
- Built an interactive dashboard with filters so a reader can drill into attendance by **season, venue, and team**.
- Put raw crowd figures in context against population trends.
- <!-- TODO: list the specific views you built, e.g. "a time-series of average attendance per season", "a venue ranking bar chart", "a map of venues by total attendance". -->

## Key findings

<!-- TODO: replace with your actual takeaways — 2 to 4 short bullets. Examples to adapt: -->
- <!-- e.g. Average attendance peaked in <year> before the COVID-affected seasons. -->
- <!-- e.g. The MCG draws the largest crowds by a wide margin; venue capacity explains most of the spread. -->
- <!-- e.g. Crowd growth has roughly tracked population growth over the period. -->

## How to open

1. Install the free [Tableau Public Desktop](https://public.tableau.com/en-us/s/download) (or Tableau Desktop).
2. Open `Assignement 1.twbx` — the `.twbx` is packaged, so the data is bundled in; no separate files needed.

Or just view it on [Tableau Public](https://public.tableau.com/app/profile/tuan.ngoc.chu/viz/Dashboard1_17762158230550/Dashboard3) — no install required.

## Repository structure

```
.
├── Assignement 1.twbx          # packaged Tableau workbook (data bundled in)
├── data/                       # raw source data
│   ├── afl_crowd.xlsx
│   ├── afl_group_2013_2022.xlsx
│   ├── attendances_by_venue_since_1997_excl_20_21.csv
│   ├── Australian Population.xlsx
│   └── archive/                # games.csv, players.csv, stats.csv
├── docs/
│   └── preview.png             # README thumbnail (add your screenshot)
├── README.md
└── .gitignore
```

## Built with

Tableau · AFL & ABS population data

## Author

**Tuan Ngoc Chu** — FIT2179 Data Visualisation 1, Monash University (Semester 1, 2026).
