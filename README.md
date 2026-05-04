# Predicting Exclusive Breastfeeding Using Machine Learning

This repository contains the implementation, experiments, and results for the study:

**"The ability of machine learning models to predict the exclusive breastfeeding"**  
📄 DOI: https://doi.org/10.21203/rs.3.rs-8506583/v1

---

## Overview

This project applies machine learning techniques to predict **Exclusive Breastfeeding (EBF) within the first six months postpartum** using clinical, demographic, and obstetric data.

The models are trained and evaluated on real-world data collected from the Iranian Maternal and Neonatal Network.

---

## Repository Structure

```text
.
├── BF-Feature-Engineering/        # Feature engineering outputs
├── catboost_info/                # CatBoost training logs
├── metrics_plots/                # Evaluation plots
├── metrics_line_plots/           # Line plots for metrics
├── metrics_line_plots_smote/     # Metrics plots (after SMOTE)
│
├── BF.ipynb                      # Main modeling notebook
├── BF-SMOTE.ipynb                # Modeling with SMOTE balancing
├── BF-Feature-Engineering.ipynb  # Feature engineering pipeline
│
├── model_evaluation_metrics.xlsx
├── model_evaluation_metrics-SMOTE.xlsx
│
├── model_results.json
├── model_results-SMOTE.json
│
├── statistics_summary_per_column.txt
├── README.md
```

---

## Key Features

- Multiple ML models implemented:
  - XGBoost
  - CatBoost
  - LightGBM
  - Random Forest
  - SVM
  - Logistic Regression
  - Neural Networks
  - KNN
  - Decision Tree

- Two experimental pipelines:
  - **Baseline models**
  - **SMOTE-balanced models**

- Feature engineering workflow included

- Full evaluation using:
  - Accuracy
  - ROC AUC
  - PR AUC
  - Precision / Recall / F1-score
  - Brier Score

---

## Main Findings

- **XGBoost achieved the best overall performance**
- Most important predictive feature:
  - **Previous breastfeeding experience**
- Other strong predictors:
  - Maternal occupation
  - Participation in birth classes
  - Mode of delivery
  - Gestational age

---

## Notebooks

| Notebook                       | Description                                 |
| ------------------------------ | ------------------------------------------- |
| `BF.ipynb`                     | Main training and evaluation                |
| `BF-SMOTE.ipynb`               | Handling class imbalance with SMOTE         |
| `BF-Feature-Engineering.ipynb` | Data preprocessing and feature construction |

---

## Results

- Raw results stored in:
  - `model_results.json`
  - `model_results-SMOTE.json`

- Evaluation tables:
  - `model_evaluation_metrics.xlsx`
  - `model_evaluation_metrics-SMOTE.xlsx`

- Visualizations:
  - `metrics_plots/`
  - `metrics_line_plots/`
  - `metrics_line_plots_smote/`

---

## How to Run

1. Open notebooks:

```bash
jupyter notebook
```

2. Run in order:

- Feature Engineering
- Base Models
- SMOTE Models

---

## Data

Due to privacy and ethical restrictions, the dataset is **not publicly available**.  
Data access may be requested from the corresponding authors of the paper.

---

## Citation

If you use this repository, please cite the following article:

```bibtex
@article{roozbeh2026ebf,
  title={The ability of machine learning models to predict the exclusive breastfeeding},
  author={Roozbeh, Nasibeh and Saffari, Mozhgan and Haghighat, Ali and Darsareh, Fatemeh and Mehrnoush, Vahid and Nami, Anna and Ghasemi, Zahra and Montazeri, Farideh and Taghavei, Elahe and Farhadnia, Sara},
  year={2026},
  doi={10.21203/rs.3.rs-8506583/v1},
  publisher={Research Square}
}
---

## License

This work is licensed under the **Creative Commons Attribution 4.0 International License (CC BY 4.0)**.

