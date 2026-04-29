# CSV Data Analysis and Model Evaluation

A [Streamlit](https://streamlit.io/) web app for quick exploration of tabular CSV data: feature overview, interactive exploratory data analysis (EDA) plots, and baseline machine learning model comparison.

## Features

- **CSV upload** — Load a `.csv` file from your machine. The app only accepts CSV files.
- **Task type** — Choose whether you are doing **Regression** or **Classification** (used for the Model Evaluation tab).
- **Target column** — Select which column is the prediction target for model training and metrics.
- **Horizontal navigation** (via `streamlit-option-menu`) between three areas:
  - **OverView** — Lists **categorical** columns (`object` dtype) and **numerical** columns (`int32`/`int64`/`float32`/`float64`).
  - **EDA** — Preview the head of the dataframe and build plots by category:
    - **Relational** — Scatter and line plots (numeric axes, optional hue).
    - **Distribution** — Histogram, KDE, and box plots for univariate numeric analysis.
    - **Categorical** — Bar plots (sum / average / median aggregations) and count plots.
  - **Model Evaluation** — Trains several scikit-learn models on an 80/20 train/test split after basic preprocessing (see below) and reports metrics.

## Tech stack

| Area | Libraries |
|------|-----------|
| UI | Streamlit, streamlit-option-menu |
| Data | pandas, numpy |
| Visualization | matplotlib, seaborn |
| ML | scikit-learn |

Dependencies are listed in `requirements.txt`.

## Project structure

```
data-visualization/
├── app.py                 # Entry point: upload, task/target selectors, tab routing
├── style.css              # Shared styles (e.g. centered title)
├── requirements.txt
├── pages/
│   ├── overview.py        # Feature-type summary
│   └── eda.py             # EDA hub and plot-type routing
├── eda_type/
│   ├── relational.py      # Scatter / line plots
│   ├── distribution.py    # Histogram / KDE / box plots
│   └── categorical.py     # Bar / count plots
└── model/
    ├── data.py            # Missing-value and duplicate handling helpers
    ├── classification.py # Logistic Regression, Decision Tree, Random Forest + accuracy
    └── regression.py     # Linear Regression, Decision Tree, Random Forest + MSE / R²
```

Run the app from the **repository root** (`data-visualization/`) so Python can resolve the `pages`, `eda_type`, and `model` packages.

## Prerequisites

- Python 3.10+ recommended (matches a typical local `venv` setup).
- A CSV dataset. For **Model Evaluation**, use a tabular dataset with a clearly defined target column.

## Installation

```bash
cd data-visualization
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## Run the app

```bash
streamlit run app.py
```

Streamlit opens a local URL in your browser (by default `http://localhost:8501`).

## Usage flow

1. Upload a CSV file.
2. Select **Type of dataset** (Regression or Classification) and the **target column**.
3. Use **OverView** to see how columns are inferred as categorical vs numerical.
4. Use **EDA** to pick a plot family, configure axes/options, then click **Generate Plot** where applicable.
5. Use **Model Evaluation** to train the bundled models and compare results. The app highlights the best model by **accuracy** (classification) or **lowest MSE** (regression), with **R²** also shown for regression.

### Preprocessing (Model Evaluation)

Shared helpers in `model/data.py`:

- **Duplicates** — Removed with `drop_duplicates()`.
- **Missing values** — Numeric columns filled with the column mean; non-numeric columns filled with the mode.

Classification additionally label-encodes object columns before fitting. For regression, features passed to scaling are expected to be numeric in typical workflows; if your CSV has non-numeric predictors, encode or drop them before modeling or extend the pipeline as needed.

## Development notes

- Plot generation in EDA uses **Generate Plot** buttons so figures refresh only when you are ready.
- Optional models (e.g. Gradient Boosting, SVM) are present in imports but commented out in the classifier/regressor dictionaries; you can re-enable them in `model/classification.py` and `model/regression.py` if desired.

## License

No license file is included in this repository. Add one if you plan to distribute or open-source the project.
