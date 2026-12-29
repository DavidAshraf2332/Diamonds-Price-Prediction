# Diamond Price Prediction

A machine-learning regression project that explores diamond attributes and predicts market price from physical measurements and quality characteristics.

## Project status

The original notebook was reviewed and reorganized into a reproducible workflow. The updated notebook includes data validation, exploratory analysis, preprocessing inside a scikit-learn pipeline, a baseline Linear Regression model, a Random Forest model, and regression evaluation.

**Important:** Model scores are intentionally not published here until the cleaned workflow has been executed end-to-end and its results verified.

## Dataset

The project uses the classic diamonds dataset with 53,940 observations and these fields:

| Column | Description |
|---|---|
| carat | Diamond weight |
| cut | Cut quality category |
| color | Diamond color grade |
| clarity | Clarity grade |
| depth | Total depth percentage |
| table | Table width percentage |
| price | Target price |
| x, y, z | Length, width, and depth in mm |

The supplied CSV also contains an `Unnamed: 0` index-like column. The notebook removes it because it is not a meaningful predictive feature.

Place the file at `data/diamonds.csv` before running the notebook. The CSV is not committed in this initial repository setup; add the supplied dataset file to that location to make the notebook runnable.

## Workflow

1. Load and inspect the data.
2. Check missing values, duplicates, data types, and invalid dimensions.
3. Explore distributions and relationships with price.
4. Split the data into training and test sets.
5. Apply one-hot encoding to categorical features and scaling to numeric features within a pipeline.
6. Train Linear Regression and Random Forest regressors.
7. Compare models using MAE, RMSE, and R² on the held-out test set.

## Repository structure

```text
.
├── data/
│   └── diamonds.csv          # Add the dataset here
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

Open `notebooks/diamonds_price_prediction.ipynb` and run the cells from top to bottom.

## Tools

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

This repository is an educational machine-learning project. Predictions are exploratory and should not be treated as professional diamond appraisals.
