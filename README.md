# Diamond Price Prediction

A machine-learning regression project that predicts diamond prices from physical measurements and quality characteristics.

## Project overview

This project explores the relationship between diamond characteristics and price, then compares a baseline Linear Regression model with a Random Forest regressor.

## Dataset

The supplied dataset contains **53,940 rows** and 11 columns, including an index-like `Unnamed: 0` column. The index column is removed before modelling.

| Feature | Description |
|---|---|
| carat | Diamond weight |
| cut | Cut quality |
| color | Diamond color grade |
| clarity | Clarity grade |
| depth | Total depth percentage |
| table | Table width percentage |
| x, y, z | Diamond dimensions in mm |
| price | Prediction target |

### Data validation

- Missing values in the supplied source: **0**
- Duplicate rows detected after removing the index column: **146**
- Rows with one or more non-positive physical dimensions: **20**
- Rows retained for modelling: **53,920**

Duplicate rows are reported but retained, while records with non-positive physical dimensions are excluded.

## Workflow

1. Load and inspect the dataset.
2. Validate missing values, duplicate rows, and physical dimensions.
3. Explore price, carat, and cut distributions.
4. Split the data into training and test sets (80/20, random state 42).
5. Impute numeric/categorical values, scale numeric features, and one-hot encode categorical features inside a scikit-learn pipeline.
6. Train and compare Linear Regression and Random Forest.
7. Evaluate using MAE, RMSE, and R².

## Verified model results

The following results were obtained by executing the notebook with the supplied dataset and a fixed 80/20 split:

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Linear Regression | 726.30 | 1,135.94 | 0.9195 |
| Random Forest | **262.92** | **518.29** | **0.9832** |

Random Forest achieved the lower test MAE and RMSE and the higher R² on this split. These are test-set results, not a guarantee of future performance.

## Repository structure

```text
.
├── data/
│   └── diamonds.csv
├── notebooks/
│   └── diamonds_price_prediction.ipynb
├── README.md
└── requirements.txt
```

## Run locally

Clone the repository and install dependencies:

```bash
git clone https://github.com/DavidAshraf2332/Diamonds-Price-Prediction.git
cd Diamonds-Price-Prediction
python -m venv .venv
pip install -r requirements.txt
jupyter notebook
```

Open `notebooks/diamonds_price_prediction.ipynb` and run all cells from top to bottom. The notebook expects the dataset at `data/diamonds.csv`.

## Tools

- Python
- pandas, NumPy
- Matplotlib, Seaborn
- scikit-learn
- Jupyter Notebook

## Author

**David Ashraf**

- Email: davidashraf2332@gmail.com
- LinkedIn: https://www.linkedin.com/in/david-ashraf-368132252

---

This is an educational machine-learning project. Its predictions are not a substitute for a professional diamond appraisal.
