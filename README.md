# Churn Prediction

This repository contains a notebook-based machine learning workflow for customer churn prediction.

## Project Contents

- `churn_prediction.ipynb` - end-to-end analysis, feature engineering, model training, and evaluation.
- `E Commerce.xlsx` - source dataset used by the notebook.
- `eda_plot.png` - exploratory data analysis visualization.
- `feature_eng_plot.png` - feature engineering visualization.
- `feature_importance.png` - model feature importance chart.
- `model_metrics.png` - evaluation metrics summary.
- `smote_plot.png` - class balancing (SMOTE) visualization.

## Requirements

Use Python 3.10+ and install common data science dependencies:

```bash
pip install pandas numpy scikit-learn imbalanced-learn matplotlib seaborn openpyxl jupyter
```

## How To Run

1. Open `churn_prediction.ipynb` in VS Code or Jupyter.
2. Ensure the Python kernel is selected.
3. Run all cells from top to bottom.
4. Review generated metrics and plots.

## Notes

- Keep `E Commerce.xlsx` in the project root so notebook file paths work without edits.
- If package errors appear, install missing dependencies and rerun the import cells.
