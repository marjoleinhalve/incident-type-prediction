# Predicting Incident Type from Place and Time

This repository contains the code of the master's thesis *Predicting Incident Type from Place and Time: A Model Comparison and District-Level Error Analysis of San Francisco Police Reports* by Marjolein Halve (MSc Data Science & Society, Tilburg University, 2026). The thesis asks to what extent the type of a police incident in San Francisco can be predicted from spatio-temporal features using machine learning models.

The models only use the time and place of an incident: the hour, the day of the week, the month, latitude and longitude, and the police district. The target is one of ten incident groups. Logistic regression, random forest, and XGBoost are compared with two dummy classifiers.

## Research questions

| | Question | Notebook | Thesis |
|---|---|---|---|
| RQ1 | How does the performance of logistic regression, random forest, and XGBoost differ in predicting incident type from spatio-temporal features? | Sections 5 and 6 | Sections 4.8.1 and 5.1 |
| RQ2 | Which spatio-temporal features contribute most to predicting the incident type? | Section 7 | Sections 4.8.2 and 5.2 |
| RQ3 | To what extent does the performance of the best model differ between police districts, and which incident types are most often misclassified within these districts? | Section 8 | Sections 4.8.3 and 5.3 |

## Repository structure

```
.
├── Thesis_Incident_Group_Prediction.ipynb   all code, from raw data to the figures and tables of the thesis
├── category_mapping.csv                     the 49 original categories and their incident group (Appendix A)
├── results/                                 all result tables as CSV files
├── figures/                                 all figures as PDF files
├── requirements.txt                         the package versions used for the thesis
├── LICENSE
└── README.md
```

The file names in `results/` contain a tag with the settings of the run, for example `full_N100000_R3_D6-8-12_E100`. All numbers in the thesis come from the run with `FULL_RUN = True`.

## Data

The data are the *Police Department Incident Reports: 2018 to Present* of the City and County of San Francisco, published on DataSF. The data are not included in this repository, because the file is too large for GitHub.

1. Download the data as CSV from [DataSF](https://data.sf.gov/Public-Safety/Police-Department-Incident-Reports-2018-to-Present/wg3w-h783).
2. Place the file in the same folder as the notebook.
3. Set `RAW_CSV` in section 1.2 of the notebook to the name of the file. The thesis used `Police_Department_Incident_Reports__2018_to_Present_20260903.csv`.

The thesis used the version downloaded on 3 September 2026, with 1,060,573 rows for 1 January 2018 to 1 September 2026. DataSF updates the data every day, and existing reports can still be changed. A new download therefore contains more incidents and can give slightly different numbers.

The data are published under the Open Data Commons Public Domain Dedication and License (PDDL).

## How to run

The analysis was run with Python 3.13.5. Install the packages with

```
pip install -r requirements.txt
```

and run the notebook from top to bottom (*Restart Kernel and Run All Cells*). Section 2 creates the clean data file `incidents_clean.parquet`. From section 3 onwards, the notebook can be started from this file.

Three settings in section 1.2 control the run:

| Setting | Meaning |
|---|---|
| `FULL_RUN` | `True` gives the settings of the thesis (nested cross-validation on 100,000 incidents with 3 repeats, final models on the whole training set). `False` gives a quick test run with smaller samples. |
| `RERUN` | `False` loads the saved results of the nested cross-validation from `results/` when they exist. `True` computes them again. |
| `RANDOM_STATE` | The seed for the whole notebook (42). |

With `FULL_RUN = True` and `RERUN = True`, the nested cross-validation takes many hours. The results of every model are saved as soon as they are ready, so an interrupted run continues where it stopped. With `RERUN = False`, the saved results are loaded and the rest of the notebook runs much faster.

## Code adapted from the lecture notebooks

Parts of the code are adapted from the four lecture notebooks of the DSS thesis course by S.M. Kia (Tilburg University, 2026), which are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

| Lecture notebook | Used for |
|---|---|
| Lecture 1: Basic ML Pipeline | preprocessing pipelines, model dictionary, reporting mean and standard deviation, bar chart, performance per subgroup |
| Lecture 2: Robust Model Evaluation | nested cross-validation, corrected paired t test with Bonferroni correction, boxplot style, bootstrap idea |
| Lecture 3.1: Model Explanation | TreeSHAP on the final model, permutation importance on test data |
| Lecture 4: Error and Fairness Analysis | normalised confusion matrix, selection rate, demographic parity difference, equalized odds difference |

Every adapted fragment in the notebook starts with a comment `# Adapted from Lecture X, section Y`, followed by what was changed. The corrected t test in Lecture 2 is itself adapted from the scikit-learn example *Statistical comparison of models using grid search*.

## Use of generative AI

Claude (Anthropic) was used to help write and debug the code, in line with the technology statement of the thesis. The author checked the code, ran all analyses, and verified the numbers in the thesis against the output of the notebook.

## Licence

The code in this repository is licensed under the MIT License (see `LICENSE`). The fragments adapted from the lecture notebooks remain under CC BY 4.0, with attribution to S.M. Kia (Tilburg University).
