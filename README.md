# Telco Customer Churn Prediction

A Kaggle-based notebook study that explores telecom churn and compares classification models on historical customer records.

## What the study covers

- Exploratory analysis of churn by customer demographics, services, contracts, and billing.
- Feature engineering, feature selection, and class balancing.
- Experiments with XGBoost, LightGBM, random forest, decision tree, and a stacking classifier.

The notebook applies oversampling before its train/test split. This can leak information into evaluation and inflate scores, so the saved outputs are exploratory. A reliable benchmark would split first, fit preprocessing on the training data, and apply resampling only within training folds.

## Data and attribution

The CSV uses the [Telco Customer Churn dataset](https://www.kaggle.com/datasets/blastchar/telco-customer-churn) available on Kaggle. The study was sourced from Kaggle. The original notebook listing and author are unconfirmed.

## Tech stack

Python, Jupyter, pandas, NumPy, Matplotlib, Seaborn, scikit-learn, imbalanced-learn, XGBoost, and LightGBM.

## Screenshot

*Placeholder for an exploratory chart showing churn by contract type.*

## Installation

```sh
git clone https://github.com/Sneha-2371/Customer-Churn-Prediction.git
cd Customer-Churn-Prediction
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m notebook
```

In PowerShell, activate the environment with `.venv\Scripts\Activate.ps1`.

## Usage

Open [Telco Customer Churn Prediction.ipynb](notebooks/Telco%20Customer%20Churn%20Prediction.ipynb) and run the cells in order. The notebook reads the bundled CSV from `data/`. The separate script in `src/` contains related feature-engineering experiments.

## License

The original notebook license is unconfirmed. Check the dataset terms on Kaggle and verify the notebook's original license before redistributing or relicensing its code.
