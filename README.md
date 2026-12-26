# Dielectron Peak Classifier

LightGBM classification workflow for CMS dielectron events, focusing on peak modeling, `GroupKFold(Run)` validation, and `No-Mass` feature ablation.

- **Validation:** `GroupKFold` grouped by `Run` to prevent run-level leakage.
- **Ablation:** Comparing performance with mass features vs. `No-Mass` to test whether predictions rely solely on mass.
- **Workflow:** Developed and run on Kaggle Notebooks.
