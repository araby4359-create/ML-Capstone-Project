# ML Capstone Project (Course AIN3101)

**Team:** Mohamed Araby, Mohamed Khaled

A complete machine learning pipeline (inspection, cleaning, EDA, regression, classification and clustering) on two raw datasets from the **UCI Machine Learning Repository**.

## Run on Google Colab

- **Adult Income:** [Open Adult_Income.ipynb in Colab](https://colab.research.google.com/github/araby4359-create/ML-Capstone-Project/blob/main/notebooks/Adult_Income.ipynb)
- **Bank Marketing:** [Open Bank_Marketing.ipynb in Colab](https://colab.research.google.com/github/araby4359-create/ML-Capstone-Project/blob/main/notebooks/Bank_Marketing.ipynb)

Choose **Runtime > Run all**. The raw data is downloaded automatically.

## Datasets

- **Adult (Census Income)**: 32,561 adults from the 1994 US census, 15 columns, target `income` (>50K). Raw file: `data/adult.csv`. Missing values are written as `?`.
  Source: Becker, B. & Kohavi, R. (1996). UCI Machine Learning Repository, https://doi.org/10.24432/C5XW20
- **Bank Marketing**: 41,188 phone calls of a Portuguese bank, 21 columns, target `y` (subscribed to a term deposit). Raw file: `data/bank-additional-full.csv` (`;`-separated). Missing values are written as `unknown`, and `pdays = 999` means "never contacted".
  Source: Moro, S., Rita, P. & Cortez, P. (2014). UCI Machine Learning Repository, https://doi.org/10.24432/C5K306

Cleaned versions: `data/adult_clean.csv`, `data/bank_clean.csv`.

## Project structure

```
ML-Capstone-Project/
├── data/        raw and clean CSV files
├── notebooks/   Adult_Income.ipynb, Bank_Marketing.ipynb (outputs saved)
├── results/     all figures
├── README.md
├── project_report.pdf
└── presentation.pdf
```

## How to run

```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
jupyter notebook
```

Start Jupyter in the project folder, open a notebook in `notebooks/` and run all cells. On Google Colab, upload the notebook and choose Runtime > Run all. Each notebook reads its raw file from a public copy online, so no upload is needed.

## Results summary

**Adult Income**
- Regression (`hours.per.week`, Linear Regression): R² 0.193, RMSE 10.97 hours. Most people work about 40 hours, so the features explain little of the variation.
- Classification (income > 50K): Logistic Regression (balanced) chosen by F1: Accuracy 0.808, Recall 0.829, F1 0.675
- Clustering: K-Means, K = 3, Silhouette 0.502; the groups separate people with capital gains (62% high earners) and capital losses (51%) from everyone else (19%)

**Bank Marketing**
- Regression (`age`, Linear Regression): R² 0.413, RMSE 7.95 years
- Classification (subscribed): Logistic Regression (balanced) chosen by Recall: Recall 0.646, F1 0.462 (the plain model catches only 21% of subscribers)
- Clustering: K-Means, K = 3, Silhouette 0.441; clients contacted in a previous campaign subscribe 63% of the time, against 5% in the high-interest-rate period

## Report

The full report (sections I-IV, decision log and reproducibility) is in [project_report.pdf](project_report.pdf).

The defense slides are in [presentation.pdf](presentation.pdf).
