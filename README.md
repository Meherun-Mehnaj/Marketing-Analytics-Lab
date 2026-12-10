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

## Running the notebooks

The notebooks run in Google Colab or a local Jupyter Notebook. Each notebook installs any extra library it needs in its first cell (for example `mlxtend`, `imbalanced-learn`, `xgboost`, `shap`), and the synthetic datasets are generated inside the notebooks with a fixed random seed, so the results can be reproduced.
