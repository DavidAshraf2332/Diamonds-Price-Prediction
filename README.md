# Diamonds Price Prediction

A machine learning project that predicts diamond prices using carat, cut, color, clarity, depth, table, and physical dimensions.

## Project workflow
1. Load and inspect the dataset.
2. Remove the exported index column and exact duplicate records.
3. Remove records with non-positive `x`, `y`, or `z` dimensions.
4. Explore distributions, correlations, and relationships with price.
5. Preprocess numeric and categorical features using a scikit-learn `ColumnTransformer`.
6. Train and compare Linear Regression and Random Forest models.
7. Evaluate using MAE, RMSE, and R².

## Dataset
Place `diamonds.csv` in the `data/` directory. The notebook expects the file at `../data/diamonds.csv` when opened from `notebooks/`.

The dataset contains 53,940 original rows. After removing the exported index column, 146 duplicate rows, and 20 records with non-positive dimensions, 53,774 rows remain.

## Model results
Using an 80/20 train-test split (`random_state=42`):

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Linear Regression | 737.71 | 1,128.91 | 0.9194 |
| Random Forest | 268.76 | 528.75 | 0.9823 |

Random Forest achieved the best results on this test split. These results are dataset- and split-specific, not a guarantee of future performance.

## Run locally
```bash
pip install -r requirements.txt
jupyter notebook notebooks/diamonds_price_prediction.ipynb
```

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

## Contact
- Email: davidashraf2332@gmail.com
- LinkedIn: https://www.linkedin.com/in/david-ashraf-368132252
