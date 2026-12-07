# Financial Stress Prediction

A simple machine-learning project that predicts the supplied target column `liquidity_stress_next_30d`.

## Files
- `financial_stress_prediction.ipynb` — analysis, charts, model comparison, validation metrics and test predictions.
- `financial_stress_predictions.csv` — predictions for the 30,000 rows in the supplied test dataset.
- `requirements.txt` — Python packages needed to rerun the notebook.

## Dataset files needed to rerun
Place the original `Train (1).csv` and `Test.csv` files in the same folder as the notebook. Alternatively, rename them `train.csv` and `test.csv`.

The training data contains 40,000 rows and 184 columns. The test data contains 30,000 rows and 183 columns. The training target is `liquidity_stress_next_30d`; it is not present in the test data.

## Run
1. Install packages: `pip install -r requirements.txt`
2. Open the notebook in Jupyter Notebook, JupyterLab or Google Colab.
3. Upload/place the two CSV files beside the notebook.
4. Run all cells from top to bottom. The notebook recreates `financial_stress_predictions.csv` and saves the trained model as `financial_stress_model.joblib`.

## Target classes
- `0` — no recorded liquidity stress in the next 30 days
- `1` — recorded liquidity stress in the next 30 days

## Validation note
The executed notebook shows the actual hold-out validation results. The selected Random Forest achieved 86.52% accuracy, 60.10% precision, 30.25% recall, 40.24% F1-score and 79.37% ROC-AUC at the default 0.50 classification threshold. Recall is relatively low, so the model misses many positive stress cases at that threshold. Do not rely on accuracy alone; threshold tuning and further validation would be needed before practical use.

This is a prediction exercise using the dataset's supplied label, not a financial diagnosis or guarantee. Confirm the target definition and permission to share the data before publishing datasets publicly. Keep restricted data in a private repository.
