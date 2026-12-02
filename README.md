# ML Capstone Project: Telco Customer Churn

Full ML pipeline on the Kaggle *Telco Customer Churn* dataset (7,043 customers, 21 columns):

| Task | Model | Result |
|---|---|---|
| Regression (MonthlyCharges) | Linear Regression | RMSE 1.05, R² 0.9988 |
| Classification (Churn) | Logistic Regression | Accuracy 80.7%, Recall 0.57 |
| Clustering | K-Means (K=3) | Silhouette 0.45 |

## Structure
```
ML-Capstone-Project/
├── data/        telco_churn_raw.csv, telco_churn_clean.csv
├── notebooks/   capstone.ipynb
├── results/     plots + metrics.json
├── README.md
└── project_report.pdf
```

## How to run
```bash
python -m venv venv && source venv/bin/activate   # Windows: venv\Scripts\activate
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
jupyter notebook notebooks/capstone.ipynb
```
Run the cells from top to bottom (the notebook reads `../data/telco_churn_raw.csv`).

## Links
- Final report: [project_report.pdf](project_report.pdf)
- Google Colab: PASTE-YOUR-COLAB-LINK-HERE
