# Forecasting DKI Jakarta’s ISPU PM2.5 Sub-Index Using Hybrid XGBoost-LSTM with Spatial Lags

Official code and dataset repository for the manuscript submitted to **Jurnal RESTI (Rekayasa Sistem dan Teknologi Informasi)**:

> **Title:** Forecasting DKI Jakarta’s ISPU PM2.5 Sub-Index Using Hybrid XGBoost-LSTM with Spatial Lags  
> **Author:** Adytta Putra Tarigan (Department of Information Systems, Universitas Trunojoyo Madura)

---

## Overview

This repository provides the reproducible experimental pipeline evaluating whether station-specific spatial lag selection from neighboring monitoring stations improves next-day forecasting of the daily ISPU $\text{PM}_{2.5}$ sub-index (`pm_duakomalima`) in DKI Jakarta.

The pipeline compares:
- **B0 (`ARIMA`):** Station-specific nonseasonal $\text{ARIMA}(p,d,q)$ baseline.
- **B1 (`Standalone XGBoost`):** Direct regression using all 70 lagged predictors.
- **B2 (`Standalone LSTM`):** Single-layer LSTM trained on all 70 lagged predictors.
- **HT (`Hybrid Temporal`):** Two-stage XGBoost gain feature selection (local lags only) + LSTM.
- **HS (`Proposed Hybrid Spatial`):** Two-stage XGBoost gain feature selection (local + spatial donor lags) + LSTM.
- **Feature-Count Controls (`HU(K)` vs. `HS(K)`):** Ablation matching total input dimensionality $K$.

---

## Dataset & Experimental Protocol

- **Coverage:** 5 air quality monitoring stations operated by DLH DKI Jakarta — `DKI1` (Bundaran HI), `DKI2` (Kelapa Gading), `DKI3` (Jagakarsa), `DKI4` (Lubang Buaya), and `DKI5` (Kebon Jeruk).
- **Panel Size:** 3,500 station-days across 700 consecutive calendar days (**January 1, 2024 – November 30, 2025**; 3,501 raw rows minus 1 invalid-date row; 3,440 observed targets and 60 missing targets).
- **Chronological Partitioning (Anti-Leakage):**
  - **Development Set (80%):** January 1, 2024 – July 13, 2025 (560 days), evaluated via 3 expanding-window cross-validation folds (350, 420, and 490 training days, each followed by a 70-day validation window).
  - **Held-Out Test Set (20%):** July 14, 2025 – November 30, 2025 (140 days).
- **Reproducibility & Statistical Testing:**
  - Feature selection seed: `42`; final model training and evaluation across **3 seeds (`42`, `2024`, `2025`)**.
  - Hypothesis testing via **10,000 paired block bootstrap resamples** (primary 7-day block length; 14-day sensitivity block length) with Holm multiple-testing correction, alongside companion paired *t*-tests and Wilcoxon signed-rank tests.

---

## Repository Contents

```text
├── Eksperimen_ISPU_XGBoost_LSTM_v2_Revised-v2.ipynb   # Main end-to-end experiment notebook
├── <dataset_ispu_dki_jakarta>.csv                     # Daily ISPU panel dataset (2024–2025)
├── LICENSE                                            # MIT License
└── README.md                                          # Project documentation
