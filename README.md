# Customer Segmentation — Online Retail dataset

**Machine Learning course project (309).** Registered project idea: **Customer Grouping**, that is, customer segmentation.

We segment the customers of a UK-based online gift retailer by their purchasing behaviour, using the public **Online Retail** dataset from the UCI Machine Learning Repository (dataset 352: 541,909 transaction lines from 1 December 2010 to 9 December 2011, 8 columns). The study window is the first 270,254 lines, ending 19 July 2011; the notebook downloads the public file and reproduces that window, so the work can be re-run by anyone.

## Deliverables

| # | Deliverable | File | Status |
|---|-------------|------|--------|
| 1 | Segments the retailer's customers into two groups by RFM and compares five clustering algorithms | `notebooks/01_customer_segmentation.ipynb` | Done |
| 2 | Predicts whether a customer makes a repeat purchase and compares seven classifiers | `notebooks/02_repeat_purchase_classification.ipynb` | Done |

Both notebooks run end to end on Google Colab with nothing installed, and locally after `pip install pandas numpy scikit-learn matplotlib seaborn ipywidgets joblib openpyxl`.

## Team

| # | Member | Part | Sections |
|---|--------|------|----------|
| 1 | Mohamed Hussein | Data and cleaning | Clustering 1 to 5, classification 1 to 4 |
| 2 | Mohamed Essam | Features and preprocessing | Clustering 6 to 9, classification 5 to 7 |
| 3 | Abdullah Hamada | Models and tuning | Clustering 10 to 12, classification 8 to 9 |
| 4 | Abdelaziz Ahmed | Selection and evaluation | Clustering 13, 16, 19 and 20; classification 10 to 11 |
| 5 | Basant Saleh | Interpretation and business | Clustering 14 to 15, classification 12 to 13 |
| 6 | Mariam Mohamed | Bonus and report | Clustering 17 to 18 and 21 to 23, classification 14 to 15 |

## Working on the project

Each member writes up their part in their own file under `docs/`, named after their part. See [CONTRIBUTING.md](CONTRIBUTING.md): one branch per person named `part-N-firstname`, edit only your own `docs/` file and your own row above, pull request title `Part N — <title>`.

The dataset and the fitted artifacts are not committed. Both notebooks load the dataset themselves, and `.gitignore` keeps `online_retail.csv`, `*.xlsx`, `*.joblib` and `*.pkl` out of the repository.
