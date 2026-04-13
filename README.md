# E-commerce Returns Prediction Challenge

Senior data scientist code challenge: predict which e-commerce orders are likely to be returned so the business can target interventions and reduce return costs.

## Business context

- Roughly **22%** of orders are returned.
- **$18** estimated cost per return.
- **$3** cost per proactive intervention; interventions **reduce return probability by about 35%**.
- The modeling goal is not only accuracy but **ROI** (who to intervene on, and at what threshold).

## Repository layout

| Path | Description |
|------|-------------|
| `ecommerce_returns_train.csv` | Training set with labels (`is_return`). |
| `ecommerce_returns_test.csv` | Holdout set with labels for evaluation. |
| `baseline_model.py` | Logistic regression baseline: preprocessing, train/eval, saves `baseline_model.pkl` and `scaler.pkl`. |
| `challenge_notebook.ipynb` | Full challenge workflow: EDA, metrics, models, and business-aligned analysis. |
| `summary.md` | Executive summary of approach, findings, and deployment considerations. |

## Data

**Target:** `is_return` (0 = kept, 1 = returned).

**Features (from CSV):** `order_id`, `customer_age`, `customer_tenure_days`, `product_category`, `product_price`, `days_since_last_purchase`, `previous_returns`, `product_rating`, `discount_applied`, `size_purchased` (often missing for non-fashion categories).

## Setup

Python **3.9+** recommended. Install dependencies:

```bash
pip install pandas numpy scikit-learn joblib matplotlib seaborn jupyter
```

Minimal install to run only `baseline_model.py`:

```bash
pip install pandas numpy scikit-learn joblib
```

Run the baseline from the repository root (so CSV paths resolve):

```bash
python baseline_model.py
```

Open the notebook:

```bash
jupyter notebook challenge_notebook.ipynb
```

## Next steps

The baseline prints accuracy and a classification report; the notebook and `summary.md` outline deeper evaluation (precision/recall, ROC-AUC, calibration, thresholding for expected value) and model improvements beyond the baseline.
