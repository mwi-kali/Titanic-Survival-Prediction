# Data sources

## Titanic passenger list (`titanic3`)

| | |
|---|---|
| File | `data/titanic3.csv`, 1,309 rows and 14 columns, committed |
| Source | Vanderbilt University Department of Biostatistics, https://hbiostat.org/data/repo/titanic3.csv, listed on https://hbiostat.org/data/ |
| Same data elsewhere | OpenML dataset 40945, "Titanic", https://www.openml.org/d/40945 |
| Compiled by | Thomas Cason (University of Virginia), from the Encyclopedia Titanica, building on the passenger list in Eaton & Haas (1994), *Titanic, Triumph and Tragedy*, edited by Michael A. Findlay, and maintained by Frank E. Harrell Jr. |
| Terms | The Vanderbilt data page grants permission to anyone to use its datasets and asks for a citation. OpenML lists the same 1,309 rows with the licence "Public". |
| Citation | "data obtained from http://hbiostat.org/data courtesy of the Vanderbilt University Department of Biostatistics" |
| Accessed | January 5, 2025 |
| SHA 256 | `db6df9666818c69a753cd85d743e01502c8518b00579b6aada0d4fc5a66ccb9d` |

Because the terms let anyone use the file, the whole list is committed and the notebooks run offline. A copy may be reused on the same terms as long as the citation above travels with it. On January 5, 2025 the hbiostat file was compared with the OpenML copy. Both hold 1,309 rows and the same 14 columns, and the class, sex, outcome, sibling, parent and fare columns match row for row.

The Kaggle competition files cover the same voyage, but the competition rules do not allow republishing those files and the Kaggle test passengers come without outcomes. The project uses `titanic3` instead, because every passenger in `titanic3` has a recorded outcome.

The passengers are historical people whose names are public record. The notebooks read a name only for the title it contains.

## Columns

The missing counts and shares come from the first table of the exploratory notebook.

| Column | Meaning | Missing | Use in the models |
|---|---|---|---|
| `pclass` | ticket class, 1, 2 or 3 | 0 | yes |
| `survived` | 1 if the passenger survived, 0 if not | 0 | the target |
| `name` | "Surname, Title. Given names", 1,307 distinct values | 0 | only the title, grouped into Mr, Mrs, Miss, Master and Other |
| `sex` | female or male | 0 | yes |
| `age` | age in years, fractional for infants, from 0.17 to 80 | 263 (0.201) | yes, with the training median filled in and a flag when missing |
| `sibsp` | siblings or spouses aboard | 0 | yes, and in `family_size` |
| `parch` | parents or children aboard | 0 | yes, and in `family_size` |
| `ticket` | ticket number, 929 distinct values | 0 | no |
| `fare` | price of the ticket in pounds | 1 (0.001) | yes, as its logarithm |
| `cabin` | cabin number | 1,014 (0.775) | no |
| `embarked` | port of embarkation, C (Cherbourg), Q (Queenstown) or S (Southampton) | 2 (0.002) | yes, with the most common port filled in |
| `boat` | lifeboat the passenger left in | 823 (0.629) | never, recorded after the sinking |
| `body` | identification number of a recovered body | 1,188 (0.908) | never, recorded after the sinking |
| `home.dest` | home and destination, as free text | 564 (0.431) | no |

The models read nine inputs, which are `pclass`, `sex`, `embarked`, the title, `age`, `fare`, `sibsp`, `parch` and `family_size`. `family_size` is `sibsp` plus `parch` plus one. The title grouping counts Mlle and Ms as Miss and Mme as Mrs, and puts every title outside Mr, Mrs, Miss and Master (doctors, clergy, officers and the like) under Other. In 1912 boys were listed as "Master", so the title picks out boys even when the age is blank. Of the 50 boys under 13 with a recorded age, 49 carry that title.

A fare is the price of a ticket, and one ticket could cover a whole family, so inside a class a high fare mostly means a larger family. The median fare is 60.00 pounds in first class, 15.05 in second and 8.05 in third. 17 passengers have a fare of zero, in all three classes.

## Columns that leak the outcome

`boat` and `body` were written down after the sinking. Of the 486 passengers with a lifeboat recorded, 477 survived (0.981), against 23 of the 823 without one (0.028). All 121 passengers with a body number died. A rule that says "survived if a lifeboat is recorded" is right for 0.976 of the list, against 0.780 for the rule on sex. In the Model Comparison notebook one extra column saying whether a lifeboat was recorded lifts the CV ROC AUC of logistic regression from 0.842 to 0.994. Both columns are dropped before any model sees the data. Even these columns are an imperfect record, with 9 passengers who had a boat and died and 23 survivors with no boat written down.

## Missingness

Missing values follow class.

| Share missing | First class | Second class | Third class |
|---|---|---|---|
| `age` | 0.121 | 0.058 | 0.293 |
| `cabin` | 0.207 | 0.917 | 0.977 |
| `fare` | 0.000 | 0.000 | 0.001 |
| `embarked` | 0.006 | 0.000 | 0.000 |

Passengers with no recorded age survived at 0.278, against 0.408 for those with one. The gap comes from class, since 208 of the 263 missing ages belong to third class passengers and 144 of those 208 to third class men. Inside each class and sex the direction is mixed and every pair of intervals overlaps. A missing age mostly marks a third class passenger, which is why the models get a flag for it. A flag for a recorded cabin would restate the ticket class almost exactly, so `cabin` is left out.

## What the data cannot show

The list covers passengers only, with no crew. Some passengers traveled under aliases or appear on more than one list, and Cason's corrections removed duplicates, so counts differ from other sources.

The list records who lived and no reasons. Every pattern in the notebooks compares groups that also differ in ways the list does not record, so nothing in it can say whether the order of loading the boats, the distance from each class's berths to the boat deck or something else decided an outcome.

Family members shared tickets and fates. The 82 passengers in families of five or more hold 17 tickets, so those outcomes are far fewer independent cases than the count suggests, and intervals that treat passengers as independent are too narrow.

Third class has the thinnest records, so the models know least about the class with the lowest survival (0.255). The true ages of the 263 passengers without one stay unknown, and the list cannot say whether the 17 zero fares mean free passage or a fare that was never written down.

Among third class women, those who boarded at Cherbourg survived at 0.710 and those from Southampton at 0.395, and the columns explain only part of that gap. With 31 women in the Cherbourg cell, the difference needs more evidence before it counts as real.
