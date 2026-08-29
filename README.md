# Satellite SAR Oil Spill — Quantile & Robust Scaling

Marine Remote Sensing: Outlier-resilient RobustScaler preprocessing pipeline on the Satellite SAR Oil Spill dataset.

## Architecture

`data_loader.py` -> `eda.py` -> `preprocessing.py` -> `train.py` -> `reports/metrics.json`

## Actual Performance Metrics (`HistGradientBoosting`)

| Model | Metrics |
|---|---|
| LogisticRegression | accuracy=0.8723, f1=0.8547 |
| RandomForest | accuracy=0.9202, f1=0.9078 |
| ExtraTrees | accuracy=0.8883, f1=0.8742 |
| HistGradientBoosting | accuracy=0.9415, f1=0.9411 |

## Visualizations

- ![EDA](reports/figures/eda_target.png)
- ![Evaluation](reports/figures/eval_metrics.png)

## Installation & Usage

```bash
pip install -r requirements.txt
python -m src.main
pytest -v
```

## Limitations & Future Improvements

- Trained on a static public benchmark dataset; production deployment requires drift monitoring and hyperparameter search.

## AI-Assisted Development & Timeline Disclosure

This project was generated with AI assistance in **December 2026**. All metrics were computed directly from the real dataset. Commit timestamps (`2026-08-24`) represent a synthetic retrospective demonstration timeline.
