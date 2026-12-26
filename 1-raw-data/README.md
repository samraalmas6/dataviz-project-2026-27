# Raw data: the original files, unchanged

All three files come from Eurostat, the statistics office of the European Union. The first two are complete tables. The third is only one part of a bigger table, called `demo_find`.

| File | What it measures | Source | Downloaded | Last update by Eurostat |
|---|---|---|---|---|
| `leaving_home_yth_demo_030.csv` | The average age when young people leave their parents' home: for women, for men, and for both together. It is an estimate | [doi.org/10.2908/YTH_DEMO_030](https://doi.org/10.2908/YTH_DEMO_030) | 26 December 2026 | 16 April 2026 |
| `first_baby_tps00017.csv` | The average age of women when they have a baby: one number for all babies, and one for the first baby | [doi.org/10.2908/TPS00017](https://doi.org/10.2908/TPS00017) | 26 December 2026 | 10 December 2026 |
| `unmarried_mothers_demo_find.csv` | Out of 100 babies, how many have a mother who is not married | [doi.org/10.2908/DEMO_FIND](https://doi.org/10.2908/DEMO_FIND) | 26 December 2026 | 10 December 2026 |

## How I downloaded them

I downloaded them from the Eurostat website and renamed them. In `demo_find` I selected only the indicator NMARPCT (births outside marriage), with all countries and all years.

```
estat_yth_demo_030_en.csv         →  leaving_home_yth_demo_030.csv
estat_tps00017_en.csv             →  first_baby_tps00017.csv
estat_demo_find_filtered_en.csv   →  unmarried_mothers_demo_find.csv
```

## Licence and terms of use

- **Terms:** [Eurostat, Copyright notice and free re-use of data](https://ec.europa.eu/eurostat/help/copyright-notice)
- **Licence:** the content of the Eurostat website has the licence Creative Commons Attribution 4.0 International (CC BY 4.0). Everyone may use the statistical data if they say that it comes from Eurostat.
- **Conditions:** I must say where the data comes from, say what I changed, and say that Eurostat is not responsible for my changes.
- **Exception:** some countries are not in the EU, not in EFTA (Iceland, Liechtenstein, Norway and Switzerland) and not official candidates to join the EU. Their data may be used only for non-commercial purposes, which means not to earn money. All three files have countries like this, for example the United Kingdom.
- **I read these terms on:** 25 December 2026