# Diamond Price Prediction

A supervised machine-learning regression project that explores diamond attributes and predicts price from physical measurements and quality characteristics.

## Project status

The original notebook has been reorganized into a clearer, reproducible workflow. The notebook includes data validation, exploratory data analysis, preprocessing in scikit-learn pipelines, Linear Regression and Random Forest models, and held-out regression evaluation.

Model metrics are not published yet: the revised notebook has not been executed end-to-end in this repository, so no performance figures are claimed.

## Dataset

The supplied dataset contains **53,940 rows** and the following fields:

| Column | Description |
|---|---|
| `carat` | Diamond weight |
| `cut` | Cut quality category |
| `color` | Diamond color grade |
| `clarity` | Clarity grade |
| `depth` | Total depth percentage |
| `table` | Table width percentage |
| `price` | Target price |
| `x`, `y`, `z` | Diamond dimensions in mm |

The original CSV also contains an `Unnamed: 0` index-like column, which is removed during loading.

### Initial data audit

- 53,940 records and 11 columns in the supplied CSV.
- No missing values were found.
- No exact duplicate rows were found.
- 20 rows contain a non-positive value in at least one of `x`, `y`, or `z`. The notebook excludes these rows as invalid physical dimensions before modeling.
- The remaining modeling dataset therefore contains 53,920 rows, assuming the supplied CSV is unchanged.

**Dataset file required:** place the supplied `diamonds.csv` at `data/diamonds.csv`. The dataset is not currently committed to this repository, so the notebook will raise a clear `FileNotFoundError` until the file is added. This keeps the repository lightweight and avoids publishing a dataset without confirming its redistribution terms.

## Workflow

1. Load the CSV and remove the index-like column.
2. Inspect data types, missing values, duplicate rows, and invalid dimensions.
3. Explore price and carat distributions, price versus carat, price by cut, and numeric correlations.
4. Separate the target (`price`) from the input features and create a reproducible 80/20 train-test split.
5. Impute missing values, scale numeric features, and one-hot encode categorical features inside a preprocessing pipeline.
6. Train and compare Linear Regression and Random Forest regressors.
7. Evaluate with Mean Absolute Error (MAE), Root Mean Squared Error (RMSE), and R² on the held-out test set.
8. Review actual-versus-predicted values and the largest absolute prediction errors.

## Repository structure

```text
.
├── data/
│   └── diamonds.csv                 # Add the supplied dataset here
├── notebooks/
│   └── diamonds_price_prediction.ipynb
├── README.md
└── requirements.txt
```

## Run locally

```bash
git clone https://github.com/DavidAshraf2332/Diamonds-Price-Prediction.git
cd Diamonds-Price-Prediction
python -m venv .venv
```

Activate the environment, then install dependencies:

```bash
pip install -r requirements.txt
jupyter notebook
```

Open `notebooks/diamonds_price_prediction.ipynb` and run all cells from top to bottom after adding the dataset to `data/diamonds.csv`.

## Tools and libraries

- Python
- pandas and NumPy
- Matplotlib and Seaborn
- scikit-learn
- Jupyter Notebook

## Author

**David Ashraf**

- Email: davidashraf2332@gmail.com
- LinkedIn: https://www.linkedin.com/in/david-ashraf-368132252

---

This is an educational machine-learning project. Its predictions are exploratory and must not be treated as professional diamond appraisals.
