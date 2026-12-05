# Semester Project — Macao Tourism and Real GDP per Capita

**CHEN LIN · MC659981 · Class F, Team 03 · University of Macau**

This folder is part of my project repository [`clin689/data-science-project`](https://github.com/clin689/data-science-project). It contains the public working copy of my team's CISC7204 semester project.

The full team archive — proposal, minutes, work plans, 25-slide deck, video and source extracts — is at
<https://github.com/dee663385/cisc7204-Class_F-Team_03-FinalProjectArchive>.

## Question

Do international overnight tourist arrivals track Macao's real GDP per capita between 2000 and 2024? The analysis is descriptive: levels (RQ1), annual growth (RQ2), and recovery against each series' own 2019 baseline (RQ3). No causal claim is made.

## Data

- Tourism: overnight tourist trips, UN Tourism via Our World in Data. Repeat visits count; same-day visitors are excluded.
- Economy: real GDP per capita at PPP in constant 2021 international dollars, World Bank `NY.GDP.PCAP.PP.KD`.
- 25 annual observations, 2000–2024, one row per calendar year.

## Key results

| Sample | n | Pearson r | Spearman ρ |
|---|---:|---:|---:|
| Full-sample levels | 25 | 0.819 | 0.834 |
| Pre-pandemic levels | 20 | 0.811 | 0.820 |
| Full-sample growth | 24 | 0.795 | 0.751 |
| Pre-pandemic growth | 19 | 0.559 | 0.567 |

Log–log slope 0.536. In 2024, arrivals reached 86.1% of 2019 and GDP per capita 83.7% — a 2.4 percentage-point gap.

## Files

- `report/` — final report (25 pages)
- `notebook/` — executed analysis notebook
- `code/analysis.py` — standalone script that regenerates the figures and result files
- `data/` — cleaned 25-row CSV and the two source extracts
- `results/` — JSON and CSV result files
- `figures/` — the four project figures

## My contribution

I proposed the Macao topic at the second team meeting, integrated the final report and its references, led the presentation (speaker order, transitions, rehearsals) and reviewed the team's second set of minutes.

## Run

```bash
pip install -r requirements.txt   # numpy, pandas, scipy, matplotlib
python code/analysis.py
```

The script uses the frozen CSV in `data/` and writes figures and result files.
