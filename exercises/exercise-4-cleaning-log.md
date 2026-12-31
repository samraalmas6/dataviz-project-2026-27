# Exercise 4: cleaning report

I cleaned all three files with KNIME. The original files are unchanged in `1-raw-data/`, and the clean files are in `2-transformations/`.

| File | Original file | Clean file | Rows before → after |
|---|---|---|---|
| 1 | `leaving_home_yth_demo_030.csv` | `leaving_home_clean.csv` | 2,331 → 382 |
| 2 | `first_baby_tps00017.csv` | `first_baby_clean.csv` | 982 → 458 |
| 3 | `unmarried_mothers_demo_find.csv` | `unmarried_mothers_clean.csv` | 2,374 → 425 |

## File 1: age when leaving home

**Plan:** keep only the female rows, and remove the columns `DATAFLOW`, `freq`, `unit` and `CONF_STATUS`.

**Added while cleaning:** keep only 2013 to 2024, remove the averages, and rename the columns.

| Step | What I did | Why | Rows |
|---|---|---|---|
| 1 | Kept the years 2013 to 2024 | File 2 covers only these years | 2,331 → 1,218 |
| 2 | Kept only women (`sex` = F) | My questions are about women | 1,218 → 406 |
| 3 | Removed `EA21` and `EU27_2020` | They are averages, not countries | 406 → 382 |
| 4 | Kept 4 of 10 columns: country, year, age, flag | The others have the same value in every row | 382 (no change) |
| 5 | Renamed the 4 columns | Clearer names | 382 (no change) |

## File 2: age at first baby

**Plan:** keep only the first baby, remove the averages, keep 4 columns and rename them.

| Step | What I did | Why | Rows |
|---|---|---|---|
| 1 | Kept only the first baby (`indic_de` = AGEMOTH1) | The file also has the age for all births | 982 → 476 |
| 2 | Removed `EA20`, `EA21` and `EU27_2020` | They are averages, not countries | 476 → 458 |
| 3 | Kept 4 of 9 columns: country, year, age, flag | The others have the same value in every row | 458 (no change) |
| 4 | Renamed the 4 columns | Clearer names | 458 (no change) |

- **No filter needed:** the file already covers 2013 to 2024, and it is only about mothers.

## File 3: births to unmarried mothers

**Plan:** keep 2013 to 2024, remove the codes that are not single countries, remove the second Germany, keep 4 columns and rename them.

| Step | What I did | Why | Rows |
|---|---|---|---|
| 1 | Kept the years 2013 to 2024 | Same years as files 1 and 2 | 2,374 → 447 |
| 2 | Removed `EA20`, `EFTA`, `EU27_2007`, `EU27_2020`, `EU28` and `DE_TOT` | The first five are groups of countries. `DE_TOT` is Germany a second time, with the same numbers as `DE` | 447 → 425 |
| 3 | Kept 4 of 9 columns: country, year, percentage, flag | The others have the same value in every row | 425 (no change) |
| 4 | Renamed the 4 columns | Clearer names | 425 (no change) |

**AI use:** Claude prepared the KNIME workflow for this file. I asked AI because it was a repetitive task: I had already built the same steps for files 1 and 2. I checked the rules and ran it.



## Limits of my data

**What is missing.** Some countries do not have all 12 years: 5 of 34 countries in file 1, 11 of 43 in file 2 and 20 of 44 in file 3. For example, the United Kingdom has no leaving-home age after 2019. I did not fill any gap, because my estimates would hide the change I want to see.

**Change of method.** The leaving-home age comes from a survey, and this survey has [new rules since 2021](https://ec.europa.eu/eurostat/cache/metadata/en/employ_esms.htm). Eurostat marks it with the flag b. I checked it in KNIME: 16 of 30 countries had their biggest change in 2021, 3 in 2020 and 2 in 2022. So 2021 is unusual. Covid started in 2020, so I cannot say for sure what caused it. I will mark 2021 in my charts, and look at 2013 to 2020 and 2021 to 2024 separately.

**Inaccuracies.** The leaving-home age is an estimate, not an exact age. In file 2, 19 values are estimated (flag e) and 9 are provisional (flag p), so they can still change.

**Possible bias.** The two ages are not about the same women: women without children are not in the first-baby age. File 3 counts all babies, not only first babies, and "not married" does not mean that the mother is alone. One average for a whole country also hides the differences inside it.