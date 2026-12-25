# Predicting skin-brightening activity

The [notebook](final_whitening_model_xgboost.ipynb) reads the [Excel workbook](082626_AUC_data_modified.xlsx), compares 12 regression models for 59 compounds tested in a cell-based assay and uses SHAP to explain the XGBoost predictions.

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

| Column | Description |
| --- | --- |
| `Compound` | Unique name used to identify each compound and assign the six test compounds |
| `SMILES` | Molecular structure used to calculate seven RDKit descriptors |
| `DFT BDE` | Bond dissociation energy calculated by density functional theory (kcal/mol) |
| `Whitening AUC` | Experimental skin-brightening area under the curve, the regression target |
| `ABTS` | Assay result used only to determine eligibility and dropped before modeling |

## Interpreting the results

The models use the same eight descriptors and five folds on 53 training compounds (seed 20261111). XGBoost had the highest mean tuning R² (−0.139436). Its training R² was 0.555433 and its six-compound test R² was 0.543571.

The test compounds were chosen after earlier results were examined. The test score is exploratory and may overestimate performance on new compounds. This notebook reproduces the fixed-split comparison and SHAP analysis only.
