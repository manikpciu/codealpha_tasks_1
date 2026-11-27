# Task 1 – Credit Scoring Model

Predict an individual's **creditworthiness** from past financial data.

- **Dataset:** German Credit Data (UCI) – 1,000 applicants, 20 features (checking account, loan amount & duration, credit history, savings, employment, …)
- **Feature engineering:** monthly payment, burden score, amount per age, long-loan flag, critical-history flag, no-savings flag
- **Models:** Logistic Regression, Decision Tree, Random Forest (class-balanced, scikit-learn pipelines)
- **Metrics:** Precision, Recall, F1-Score, ROC-AUC + 5-fold cross-validation

| Model | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|
| Logistic Regression | 0.838 | 0.664 | 0.741 | 0.761 |
| Decision Tree | 0.870 | 0.571 | 0.690 | 0.709 |
| **Random Forest** | 0.857 | 0.729 | **0.788** | **0.798** |

Best model saved as `credit_scoring_model.pkl`.

**Run:** open `credit_scoring.ipynb` and run all cells (data downloads automatically).
