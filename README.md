# Titanic Survival Prediction

The notebooks fit survival models to the 1,309 passengers on the Titanic list and compare each one with a rule that uses sex alone. A second set of checks asks whether the scores work as probabilities and which passengers the wrong calls land on.

![Python](https://img.shields.io/badge/python-3.12%20%7C%203.13-blue)

## The question

The project asks how much the facts known when the ship sailed say about a passenger's chance of surviving. How far does sex alone get, and which columns add anything once sex and class are known? Does a fitted model beat the rule on sex by more than the noise, and can the fitted models be told apart? Do the champion's scores mean what the numbers say, for all passengers and inside each sex, class and age band? What stands behind the score of one passenger? `boat` and `body` were filled in after the sinking and record the answer, so both stay out of every model.

## The data

`data/titanic3.csv` is the `titanic3` list from the Vanderbilt University Department of Biostatistics, with 1,309 passengers, no crew and 14 columns. Of the 1,309 passengers, 500 survived, a rate of 0.382. Age is missing for 263 passengers (0.201), and 208 of those 263 traveled in third class. Each notebook holds out a quarter of the passengers, stratified on survival with seed 42, leaving 981 to train on and 328 held out. [DATA_SOURCES.md](DATA_SOURCES.md) gives the source, its terms, the meaning of each column, the columns that leak the outcome and the gaps.

## Results

All five candidates share the same cross validation folds on the 981 training passengers (three repeats of five folds). Each is then refitted on all 981 and scored once on the 328 held out passengers. The figures come from the Model Comparison notebook, run with seed 42.

| Model | CV ROC AUC (mean ± sd) | Held out ROC AUC (95% bootstrap interval) | Brier | Log loss | ECE | Accuracy at 0.5 |
|---|---|---|---|---|---|---|
| Base rate (no model) | 0.5000 ± 0.0000 | 0.500 | 0.236 | 0.665 | 0.001 | 0.619 |
| Rule on sex | 0.7528 ± 0.0251 | 0.784 (0.738 to 0.829) | 0.160 | 0.499 | 0.026 | 0.799 |
| Logistic regression | 0.8420 ± 0.0256 | 0.880 (0.837 to 0.919) | 0.127 | 0.411 | 0.056 | 0.826 |
| Random forest (champion) | 0.8507 ± 0.0228 | 0.892 (0.855 to 0.925) | 0.123 | 0.393 | 0.045 | 0.841 |
| Gradient boosting | 0.8337 ± 0.0245 | 0.879 (0.837 to 0.914) | 0.131 | 0.424 | 0.046 | 0.814 |

Every fitted model beats the rule on sex, and none clearly beats another. The top of the rule's held out interval (0.829) is below the bottom of every model's interval (0.837 or higher), and the three model intervals overlap almost completely. On the same 1,000 bootstrap resamples the forest leads logistic regression by 0.012, with an interval from minus 0.011 to 0.037. A rule fixed in advance ships the simplest model whose mean CV ROC AUC is within one standard error of the best. The forest is the champion because with seed 42 logistic regression misses that line by 0.0028. On seeds 1 to 4 the same rule picks logistic regression instead, and the seed 42 split happens to give the forest its best held out score of six seeds, so a held out ROC AUC of about 0.85 is a fairer expectation. Lower is better for the Brier score and log loss. ECE cannot rank these models. A perfectly calibrated model with the forest's scores would show an ECE of 0.050 on average by chance on 328 passengers, which is more than the forest's own 0.045. Accuracy counts a score of 0.5 or more as a call of survival, and the base rate's 0.619 is the share of held out passengers who died.

## The notebooks

Read the notebooks in this order. Each one reads `data/titanic3.csv` and rebuilds every model it needs with seed 42, so any notebook also runs on its own.

| Notebook | Question it answers | Run time |
|---|---|---|
| [Exploratory Data Analysis](notebooks/Titanic_Survival_Prediction_Exploratory_Data_Analysis_%28EDA%29.ipynb) | Who survived by sex, class, age, title, family and port, what is missing and for whom, and which columns give the outcome away? | well under a minute |
| [Model Comparison](notebooks/Titanic_Survival_Prediction_Model_Comparison.ipynb) | How much does each model add to the rule on sex, can the models be told apart, and how far does the choice of champion depend on the seed? | about a minute |
| [Calibration and Fairness Checks](notebooks/Titanic_Survival_Prediction_Calibration_and_Fairness_Checks.ipynb) | Can the champion's scores be read as probabilities inside each group, and how do its errors at a threshold of 0.5 split by sex, class and age? | about 20 seconds |
| [Scoring the Examples](notebooks/Titanic_Survival_Prediction_Scoring_the_Examples.ipynb) | What stands behind the scores of a first class woman (0.996), a second class boy with no recorded age (0.531) and a third class man (0.097), and how far does one input move each score? | under half a minute |

## Quickstart

```bash
make setup       # uv sync --locked into .venv
make notebooks   # rerun all notebooks in place and keep the outputs
make check       # ruff, then execute every notebook without saving
```

`uv run jupyter lab` opens the notebooks when jupyterlab is installed in `.venv`. The project does not list jupyterlab as a dependency, so on a fresh setup `uv run --with jupyterlab jupyter lab` adds it for that session only. `make help` lists every target.

## Project structure

```text
Titanic-Survival-Prediction/
├── data/
│   └── titanic3.csv            the passenger list, 1,309 rows
├── notebooks/
│   ├── Titanic_Survival_Prediction_Exploratory_Data_Analysis_(EDA).ipynb
│   ├── Titanic_Survival_Prediction_Model_Comparison.ipynb
│   ├── Titanic_Survival_Prediction_Calibration_and_Fairness_Checks.ipynb
│   └── Titanic_Survival_Prediction_Scoring_the_Examples.ipynb
├── .gitattributes
├── .gitignore
├── .pre-commit-config.yaml
├── DATA_SOURCES.md
├── Makefile
├── README.md
├── pyproject.toml
└── uv.lock
```

## Tech stack

| Part | Choice |
|---|---|
| Language | Python 3.12 and 3.13 |
| Environment | uv with `uv.lock`, `package = false` |
| Data | pandas, NumPy |
| Models and metrics | scikit-learn (logistic regression, random forest, histogram gradient boosting), threadpoolctl |
| Plots | seaborn on matplotlib |
| Notebook execution | Jupyter through nbclient and ipykernel |
| Lint and format | ruff, pre-commit |

## Limitations and next steps

Everything rests on one list and one split of 328 held out passengers, with groups as small as 28. None of the models was tuned, so the comparison covers three particular configurations. The standard error behind the selection rule treats 15 overlapping folds as independent, so it is too small, and six seeds show that the champion flips easily without saying how often.

The calibration checks find no miscalibration beyond chance, which falls short of showing that the forest is calibrated. Third class is the only group whose calibration gap has an interval that excludes zero (0.064, from 0.014 to 0.119), and the forest was not recalibrated.

At a threshold of 0.5 the forest catches 0.956 of the held out women who survived and 0.229 of the men, and it calls 0.452 of the women who died survivors against 0.041 of the men. No held out man titled "Mr" who survived scored above 0.452. Raising the men's true positive rate to the women's needs a threshold of 0.075 for men and takes overall accuracy from 0.841 to 0.500. With base rates this unequal, calibration inside each sex and equal error rates across the sexes cannot both hold, and the list holds no columns that separate the adult men who lived.

A blank age counts against a passenger. Every boy titled "Master" with no recorded age among the training passengers was in third class, so the second class boy with no age scores 0.531, and any age from 1 to 14 would raise the score to between 0.669 and 0.847. A single score is reliable to its first decimal place at most.

The list records outcomes and no reasons, so no result here shows a cause of survival. The 82 passengers in families of five or more share 17 tickets, so the family results rest on far fewer independent cases than the counts suggest.

Filling a missing age from the title is the first change worth testing. Tuning the three models and rerunning the comparison on many more seeds would show how often the champion flips.
