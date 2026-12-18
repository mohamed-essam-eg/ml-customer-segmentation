# Customer Segmentation — Online Retail dataset

**Machine Learning course project (309).** Registered project idea: **Customer Grouping**, that is, customer segmentation.

We segment the customers of a UK-based online gift retailer by their purchasing behaviour, using the public **Online Retail** dataset from the UCI Machine Learning Repository (dataset 352: 541,909 transaction lines from 1 December 2010 to 9 December 2011, 8 columns). The study window is the first 270,254 lines, ending 19 July 2011; the notebook downloads the public file and reproduces that window, so the work can be re-run by anyone.

## Deliverables

| # | Deliverable | File | Status |
|---|-------------|------|--------|
| 1 | Customer segmentation: cleaning, RFM features, K-Means tuned with `GridSearchCV`, comparison of five clustering algorithms, segment profiles and business recommendations | `notebooks/01_customer_segmentation.ipynb` | Complete |
| 2 | Repeat-purchase classification: predicting whether a customer buys again | `notebooks/02_repeat_purchase_classification.ipynb` | In progress |

The clustering notebook runs end to end on Google Colab with nothing installed, and locally after `pip install pandas numpy scikit-learn matplotlib seaborn ipywidgets joblib openpyxl`.

## Team

| # | Member | Part |
|---|--------|------|
| 1 | Mohamed Hussein | Dataset acquisition, cleaning and transaction-level exploratory analysis (sections 2 to 5) |
| 2 | Mohamed Essam | RFM feature construction, outlier treatment and scaling (sections 6 to 9) |
| 3 | Abdullah Hamada | K-Means tuning, comparison of the clustering algorithms and final model selection (sections 10 to 13, 17 to 19) |
| 4 | Abdelaziz Ahmed | Segment profiles, business recommendations and the interactive segment predictor (sections 14 to 16, 21 to 22) |
| 5 | Basant Saleh | Classification notebook: repeat-purchase prediction |
| 6 | Mariam Mohamed | Report, presentation and the project conclusion (section 23) |

## Working on the project

See [CONTRIBUTING.md](CONTRIBUTING.md): one branch per person named `part-N-firstname`, edit only your own notebook or file, pull request title `Part N — <title>`.

The dataset and the fitted artifacts are not committed. Both notebooks load the dataset themselves, and `.gitignore` keeps `online_retail.csv`, `*.xlsx`, `*.joblib` and `*.pkl` out of the repository.
