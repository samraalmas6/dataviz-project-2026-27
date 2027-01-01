# Exercise 6: merge log

## Why I merged

For Q1 I need the age when leaving home and the age at first baby in the same row. So I joined my two clean files in KNIME.

## The two files

Both files are in the folder `2-transformations`, and both have country, year, age and flag. I did not change them: I saved the result in a new file.

| File | What it has | Rows |
|---|---|---:|
| [leaving_home_clean.csv](../2-transformations/leaving_home_clean.csv) | Age when leaving home | 382 |
| [first_baby_clean.csv](../2-transformations/first_baby_clean.csv) | Age at first baby | 458 |

## The key

My key is **country and year together**. I cannot use only the country, because every country has many years.

I used the **Joiner** node. It joins two rows only when both the country and the year are the same. My workflow is in [2-transformations/knime/join_and_gap](../2-transformations/knime/join_and_gap).

## The result

| Rows | Number | What it means |
|---|---:|---|
| Matched | 363 | They have both ages |
| Only in the first file | 19 | No age at first baby |
| Only in the second file | 95 | No age when leaving home |

I read these numbers in KNIME, in the Joiner and the Value Counter nodes.

I also checked that I did not lose or double any row:

- First file: 363 + 19 = 382
- Second file: 363 + 95 = 458

## Rows without a match

These rows are not in the new file, because one of the two ages is missing.

**Only in the first file (19 rows)**

| Country | Years |
|---|---:|
| Montenegro | 8 |
| Türkiye | 6 |
| Bosnia and Herzegovina | 4 |
| United Kingdom | 1 |

**Only in the second file (95 rows)**

| Country | Years |
|---|---:|
| Iceland | 12 |
| Switzerland | 12 |
| Albania | 11 |
| Georgia | 10 |
| Moldova | 10 |
| Norway | 8 |
| Azerbaijan | 7 |
| Belarus | 6 |
| Ukraine | 6 |
| Armenia | 5 |
| Kosovo | 4 |
| Liechtenstein | 3 |
| Serbia | 1 |

## Corrections

I did not need to make any corrections.

## The new file

The new file is [ages_and_gap.csv](../2-transformations/ages_and_gap.csv), with 363 rows. It has the country, the year, the two ages and their flags.

I added one new column, `gap_years`: the age at first baby minus the age when leaving home, with one decimal. I made it with the **Math Formula** node:

```
round($age_first_baby$ - $age_leaving_home$, 1)
```

I use this file for my analysis.

## AI use

Claude explained the KNIME nodes to me, suggested the Math Formula node and its formula for `gap_years`, and wrote and formatted this text in simple English. I checked it.