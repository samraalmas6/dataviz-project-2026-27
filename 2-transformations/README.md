# Transformations: every step, formula or code, in order

## What the columns mean

| Column | Meaning | Unit |
|---|---|---|
| `country` | Eurostat's country code (`EL` is Greece, `UK` is the United Kingdom) | 2 letters |
| `year` | Year of the data | year |
| `age_leaving_home` | Average age when women leave their parents' home (an estimate) | years |
| `age_first_baby` | Average age of women when their first child is born | years |
| `gap_years` | The gap: age at the first baby minus age when leaving home | years |
| `pct_births_unmarried` | Share of babies whose mother is not married | percent (%) |
| `flag_...` | Eurostat's warning about a value: b = break in the series, e = estimated, p = provisional. Two letters mean both. Empty means no warning | letter |

## How to repeat the cleaning

I used KNIME Analytics Platform 5.12. The workflows are in `knime/`.

1. Open KNIME and choose the main folder of this repository as the workspace, because the file paths start there.
2. Open a workflow in `2-transformations/knime` and run all the boxes (Shift+F7).

| Workflow | Reads from 1-raw-data | Writes in 2-transformations |
|---|---|---|
| `leaving_home_tidy` | `leaving_home_yth_demo_030.csv` | `leaving_home_clean.csv` |
| `first_baby_tidy` | `first_baby_tps00017.csv` | `first_baby_clean.csv` |
| `unmarried_mothers_tidy` | `unmarried_mothers_demo_find.csv` | `unmarried_mothers_clean.csv` |

After these, run `join_and_gap`. It reads `leaving_home_clean.csv` and `first_baby_clean.csv`, matches them by country and year, adds `gap_years` and writes `ages_and_gap.csv`.
