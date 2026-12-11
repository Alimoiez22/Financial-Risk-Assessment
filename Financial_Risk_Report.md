> **Correction, December 2026:** the scores in this report are wrong (for example, an F1 of 0%). The correct results are in the [README](README.md).

# Financial Risk Assessment — Portfolio Report
**Date:** 2025-08-17  
**Analyst:** Ali Moiez  

## 1) Objective
Assess and predict financial risk (e.g., default/fraud/churn) using machine learning. Translate technical results into business decisions that reduce loss and improve ROI.

## 2) Data & Features
- Tabular dataset with customer/transaction attributes.
- Target label indicates risky vs non‑risky outcome.
- Feature engineering: missing handling, outlier capping, scaling/encoding, ratios.

## 3) Methodology
**Preprocessing**
- Stratified split; numeric scaling; categorical encoding; leakage checks.
- Imbalance handling via class_weight/SMOTE/undersampling.

**Modeling**
- Baselines: Logistic Regression, Decision Tree.
- Ensembles: Random Forest, Gradient Boosting.
- Threshold tuning by business objective.

**Evaluation Metrics**
- Accuracy, ROC AUC, Precision/Recall/F1, Confusion Matrix; cost-sensitive KPIs.

## 4) Results (auto‑extracted from your notebook)
- **Accuracy:** 99.40%
- **ROC AUC:** 1.000
- **Precision:** 100.00%
- **Recall:** 100.00%
- **F1-score:** 0.00%
- **Confusion Matrix:**
  - TP: 0
  - TN: —
  - FP: —
  - FN: —

## 5) Key Visuals
![Chart](images/notebook_image_1.png)

![Chart](images/notebook_image_2.png)

![Chart](images/notebook_image_3.png)

## 5) Insights & Business Interpretation
- Risk drivers via feature importance.
- Operating threshold balances approvals vs losses.
- Policy simulations show impact on KPIs.
- Monitoring for drift/decay.

## 6) Recommendations
1. Cost‑sensitive thresholding.
2. Champion–Challenger testing.
3. SHAP explainability.
4. Drift dashboard and retraining cadence.

## 7) Reproducibility
- Notebook: `Financial_Risk_Assessment.ipynb`
- Artifacts: model, pipeline, plots.
- Rerun notebook and export figures into `docs/images/`.

---

### Appendix — Interview Talking Points
Non‑technical: We predict risky cases to reduce loss; tuned threshold to balance risk vs approvals.

Technical: Stratified split; impute/encode/scale; class imbalance; LR/GBM; ROC AUC & cost‑F1; threshold optimization; monitoring.
