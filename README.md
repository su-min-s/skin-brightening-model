# Predicting skin-brightening activity

The [notebook](final_whitening_model_xgboost.ipynb) reads the [Excel workbook](skin_brightening_AUC_data.xlsx), compares 12 regression models for 59 compounds tested in a cell-based assay and uses SHAP to explain the XGBoost predictions.

## Run the notebook

From the repository root, create an environment with Python 3.9.19. For example, with Conda and JupyterLab, run

```bash
conda create -n whitening-auc python=3.9.19 pip
conda activate whitening-auc
python -m pip install -r requirements.txt jupyterlab
python -m jupyterlab final_whitening_model_xgboost.ipynb
```

Run all cells in order. The notebook writes the model comparison, predictions, grid search results, parity plots and SHAP analysis to `results/`. It uses four parallel workers for grid search.

## Data

The notebook reads five columns from the `89 compounds` sheet. It excludes 5-HCA and drops rows with missing AUC, ABTS or DFT BDE values, retaining 59 of 89 compounds. Keep the original row order to reproduce the training folds.
