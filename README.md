# ML-Based Modeling of Monthly Nile Streamflow (Lake Nasser / Dongola)

This repository contains an AI-assisted machine learning workflow for predicting monthly Nile River inflow at **Dongola** (upstream of Lake Nasser) using upstream hydro-climatic variables from **GEOGloWS** and climate records.

## 📊 Project Overview
- **Target Variable:** Monthly Nile Inflow at Dongola (`m³/s`)
- **Train / Test Split:** Chronological 80/20 split
  - **Train:** `1977-03` to `2016-12` (478 months)
  - **Test:** `2017-01` to `2026-12` (120 months)
- **Evaluation Metric:** Kling-Gupta Efficiency (**KGE**) and its components ($r$, $\alpha$, $\beta$)

## 🏆 Model Comparison Results (Test Period: 2017–2026)

| Rank | Model | KGE | r (Corr) | alpha (Var) | beta (Bias) |
| :---: | :--- | :---: | :---: | :---: | :---: |
| 1 | **Ridge Regression** | **0.8456** | 0.9389 | 1.0353 | 1.1373 |
| 2 | Random Forest | 0.8080 | 0.9403 | 1.0261 | 1.1806 |
| 3 | Gradient Boosting | 0.7947 | 0.9349 | 1.0479 | 1.1888 |
| 4 | SVR (RBF) | 0.7814 | 0.9319 | 1.0048 | 1.2077 |
| 5 | Monthly Climatology (Baseline) | 0.7413 | 0.9003 | 0.9997 | 1.2387 |

> **Key Finding:** All 4 ML models outperformed the Monthly Climatology baseline (KGE = 0.7413). **Ridge Regression** ranked #1 with **KGE = 0.8456** (+14.1% improvement over baseline).

## 📈 Best Model vs. Baseline Hydrograph
![Best Model vs Baseline](best_model_vs_baseline.png)

## 📂 Repository Contents
- `ml_streamflow_lake_nasser.ipynb` — Complete Google Colab / Jupyter notebook
- `nile_hydro_dataset.csv` — Processed monthly hydro-climatic dataset
- `kge_comparison.csv` — Summary table of KGE scores across all models
- `best_model_vs_baseline.png` — Observed vs. predicted monthly hydrograph (2017–2026)
- `requirements.txt` — Python dependencies
- `LICENSE` — MIT License

## 🚀 How to Run
```bash
pip install -r requirements.txt
jupyter notebook ml_streamflow_lake_nasser.ipynb
```
