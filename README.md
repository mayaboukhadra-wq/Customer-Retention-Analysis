# Customer Retention Analysis

A portfolio project exploring telecom customer churn and a data-driven retention strategy. The workflow joins customer and usage records, explores churn patterns, trains a leakage-conscious baseline classifier, evaluates ranking performance, and frames a retention pilot.

## Project structure
- `data/raw/`: add permitted source CSV files here
- `notebooks/customer_retention_analysis.ipynb`: end-to-end analysis
- `reports/PROJECT_SUMMARY.md`: project overview
- `requirements.txt`: Python dependencies
- `NOTICE.md`: data and confidentiality notice

## Dataset setup
The notebook expects `Client.csv` and `Record.csv` in `data/raw/`. They are intentionally not included. Obtain the dataset from an authorized source and confirm redistribution and portfolio-use permissions before adding it. The files are joined on `Customer_ID`; `Record.csv` must contain a binary `churn` target.

## Run locally
```bash
python -m venv .venv
# Windows: .venv\\Scripts\\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook notebooks/customer_retention_analysis.ipynb
```

## Methodology
1. Load and join the two source tables.
2. Inspect churn prevalence, missingness, revenue and usage patterns.
3. Split into training and test sets before fitting preprocessing steps.
4. Impute and one-hot encode inside a scikit-learn pipeline.
5. Train an XGBoost classifier and evaluate ROC-AUC, precision, recall and a confusion matrix.
6. Review feature importance and estimate an illustrative high-risk-segment scenario.

## Limitations
- This is a learning/portfolio adaptation, not a production churn system.
- Results are not verified until the notebook is run with an authorized dataset.
- A high-risk score is not proof that a customer can be retained; campaign impact requires a controlled experiment.
- The financial scenario is illustrative, not profit, realized savings or validated ROI.
- Check data licensing and course confidentiality requirements before publishing derivative material.

## Tools
Python, pandas, NumPy, Matplotlib, seaborn, scikit-learn, XGBoost and Jupyter.
