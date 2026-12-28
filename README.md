# Marketing Analytics Lab (DS 4115)

Lab demo tasks for **DS 4115 – Marketing Analytics** at United International University (10th Trimester, Fall 2026).

**Student:** Meherun Mehnaj Miti  
**ID:** 0152330122

Each `LAB DEMO` folder holds one lab: the lab manual, the work files (Excel / Python notebook / dashboards), the datasets used or generated, and the report where one was required.

## Labs

| Lab | Topic | Tools | Main files |
|---|---|---|---|
| [LAB DEMO 1](LAB%20DEMO%201) | E-Commerce Cohort & Metric Analysis (cohort revenue, AOV, CAC) | Excel (XLOOKUP, Pivot Tables), Python | `0152330122_Demo_1.xlsx`, `Meherun_Mehnaj_Demo_1.py`, `Meherun_Mehnaj_Demo1_Steps.pdf` |
| [LAB DEMO 2](LAB%20DEMO%202) | Exploratory Data Analysis & Digital Conversion Funnel | Python (pandas, seaborn) | `Lab2_Conversion_Funnel_EDA_0152330122.ipynb`, `ga4_sample_session_logs.csv` |
| [LAB DEMO 3](LAB%20DEMO%203) | Customer Segmentation with RFM Analysis & K-Means Clustering | Python (scikit-learn), Tableau | `Lab3_RFM_KMeans_Clustering.ipynb`, `Lab3_RFM_Tableau_Dashboard.twb`, `Lab3_RFM_Report_0152330122.pdf` |
| [LAB DEMO 4](LAB%20DEMO%204) | Market Basket Analysis with the Apriori Algorithm | Python (mlxtend), Power BI | `Lab4_Market_Basket_Apriori.ipynb`, `Lab4_Market_Basket_PowerBI.pbix`, `Lab4_Market_Basket_Report_0152330122.pdf` |
| [LAB DEMO 5](LAB%20DEMO%205) | Subscription Churn Prediction with SMOTE, Logistic Regression, XGBoost, ROC-AUC & SHAP | Python (scikit-learn, imbalanced-learn, XGBoost, SHAP) | `Lab5_Subscription_Churn_SHAP.ipynb`, `Lab5_Subscription_Churn_SHAP.html`, `Lab5_Subscription_Churn_Report_0152330122.pdf`, `plots/` |
| [LAB DEMO 6](LAB%20DEMO%206) | 12-Month Customer Lifetime Value (BG/NBD & Gamma-Gamma) & Seasonal Demand Forecasting (Prophet) | Python (lifetimes, Prophet), Power BI | `Lab6_CLV_Prophet_Forecasting.ipynb`, `Lab6_CLV_Prophet_PowerBI_0152330122.pbix`, `Lab6_CLV_Prophet_PowerBI_0152330122.pdf` |
| [LAB DEMO 7](LAB%20DEMO%207) | A/B Test Power Analysis, Chi-Square & Welch's t-Test, Confidence Intervals | Python (SciPy, statsmodels), Excel | `Lab7_AB_Testing_Power_Stats.ipynb`, `Lab7_AB_Verification_0152330122.xlsx`, `Lab7_AB_Testing_Report_0152330122.pdf` |
| [LAB DEMO 8](LAB%20DEMO%208) | Causal Inference with Propensity Score Matching (PSM) & Difference-in-Differences (DiD) | Python (scikit-learn, statsmodels), Power BI | `Lab8_PSM_DiD_Causal_Inference.ipynb`, `Lab8_Causal_Inference_PowerBI.pbix`, `Lab8_Causal_Inference_PowerBI.pdf`, `Lab8_PSM_DiD_Report_0152330122.pdf` |

## Running the notebooks

The notebooks run in Google Colab or a local Jupyter Notebook. Notebooks that need extra libraries install them in the first code cell (for example `mlxtend`, `xgboost`, `shap`, `prophet`). Labs 7 and 8 use `scipy`, `statsmodels` and `scikit-learn`, which Colab already includes. All the synthetic datasets are generated inside the notebooks with a fixed random seed, so the results can be reproduced.
