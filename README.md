# ML Capstone Project (Course AIN3101)

**Team:** Mohamed Araby, Mohamed Khaled

A machine learning pipeline (cleaning, EDA, regression, classification and clustering) on two datasets from the **UCI Machine Learning Repository**.

## Run on Google Colab

- **Adult Income:** [Open Adult_Income.ipynb in Colab](https://colab.research.google.com/github/araby4359-create/ML-Capstone-Project/blob/main/notebooks/Adult_Income.ipynb)
- **Bank Marketing:** [Open Bank_Marketing.ipynb in Colab](https://colab.research.google.com/github/araby4359-create/ML-Capstone-Project/blob/main/notebooks/Bank_Marketing.ipynb)

Choose **Runtime > Run all**. The raw data is downloaded automatically.

## Datasets

- **Adult (Census Income)**: 32,561 adults from the 1994 US census, 15 columns, target `income` (>50K). Raw file: `data/adult.csv`. Missing values are written as `?`.
  Source: Becker, B. & Kohavi, R. (1996). UCI Machine Learning Repository, https://doi.org/10.24432/C5XW20
- **Bank Marketing**: 41,188 phone calls of a Portuguese bank, 21 columns, target `y` (subscribed to a term deposit). Raw file: `data/bank-additional-full.csv` (`;`-separated). Missing values are written as `unknown`.
  Source: Moro, S., Rita, P. & Cortez, P. (2014). UCI Machine Learning Repository, https://doi.org/10.24432/C5K306

Duplicates and incomplete rows are removed. Cleaned versions: `data/adult_clean.csv` (30,139 rows), `data/bank_clean.csv` (30,478 rows).

## Project structure

```
ML-Capstone-Project/
├── data/        raw and clean CSV files
├── notebooks/   Adult_Income.ipynb, Bank_Marketing.ipynb (outputs saved)
├── results/     figures from the notebooks
├── README.md
├── project_report.pdf
└── presentation.pdf
```

## How to run locally

```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
jupyter notebook
```

Open a notebook in `notebooks/` and run all cells. An internet connection is needed to download the data.

## Results summary

**Adult Income**
- Regression (`hours.per.week`, Linear Regression): R² 0.179, RMSE 10.70 hours
- Classification (income > 50K): balanced Logistic Regression has the best F1 of four models: Accuracy 0.811, Recall 0.85, F1 0.69
- Clustering: K-Means, K = 3. Income is one of the inputs, so the groups are split by income

**Bank Marketing**
- Regression (`age`, Linear Regression): R² 0.411, RMSE 7.99 years
- Classification (subscribed): Logistic Regression: Accuracy 0.898, Recall 0.43, F1 0.52. It uses `duration`, which is only known after the call
- Clustering: K-Means, K = 4, on age, number of calls and call duration

## Report

The full report, including the limitations of these results, is in [project_report.pdf](project_report.pdf).

The slides in [presentation.pdf](presentation.pdf) were made for the previous version of the notebooks, so their numbers differ from the report.
