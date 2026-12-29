# Diamonds Price Prediction

[![Validate Diamonds Notebook](https://github.com/DavidAshraf2332/Diamonds-Price-Prediction/actions/workflows/validate-notebook.yml/badge.svg)](https://github.com/DavidAshraf2332/Diamonds-Price-Prediction/actions/workflows/validate-notebook.yml)

A machine learning regression project that predicts diamond prices from carat, cut, color, clarity, depth, table, and physical dimensions.

## Project overview

This project explores the diamonds dataset, prepares the data, trains regression models, and compares their performance using standard regression metrics.

## Dataset

- Original dataset: **53,940 rows**.
- Missing values: **0**.
- Exact duplicate records removed: **146**.
- Records with non-positive physical dimensions (`x`, `y`, or `z`) removed after deduplication: **19**.
- Final cleaned dataset: **53,775 rows**.

The dataset is stored at `data/diamonds.csv`.

## Workflow

1. Load and inspect the dataset.
2. Remove the exported index column.
3. Check missing values and descriptive statistics.
4. Remove exact duplicate rows and records with physically invalid dimensions.
5. Explore distributions, correlations, and feature relationships.
6. Split the data into training and testing sets (80/20, random state 42).
7. Preprocess numeric and categorical features with a scikit-learn `ColumnTransformer`.
8. Train and compare Linear Regression and Random Forest.
9. Evaluate models using MAE, RMSE, and R².

Categorical features are one-hot encoded inside each model pipeline. Preprocessing is fitted on the training data to avoid leakage from the test set.

## Model performance

Results from the saved notebook execution on the held-out test set:

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Linear Regression | 737.71 | 1,128.91 | 0.9194 |
| Random Forest | 268.76 | 528.75 | 0.9823 |

**Random Forest** achieved the lowest RMSE and the best overall test-set performance in this experiment. Metrics are specific to this dataset and split and do not guarantee performance on unseen real-world data.

## Repository structure

```text
Diamonds-Price-Prediction/
├── data/
│   └── diamonds.csv
├── notebooks/
│   └── diamonds_price_prediction.ipynb
├── README.md
└── requirements.txt
```

## Run locally

From the repository root:

```bash
python -m venv .venv
# Windows:
.venv\\Scripts\\activate
# macOS / Linux:
source .venv/bin/activate

pip install -r requirements.txt
jupyter notebook notebooks/diamonds_price_prediction.ipynb
```

The notebook automatically checks both `data/diamonds.csv` and `../data/diamonds.csv`, so it can also be run from the repository root or from the `notebooks/` directory.

## Libraries

- Python, pandas, NumPy
- Matplotlib, Seaborn
- scikit-learn
- Jupyter Notebook

## Contact

- Email: davidashraf2332@gmail.com
- LinkedIn: https://www.linkedin.com/in/david-ashraf-368132252
