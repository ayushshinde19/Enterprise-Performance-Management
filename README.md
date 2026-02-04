# Oracle EPM Predictive Intelligence: Project Risk & Cost Forecasting

## 🚀 Overview
This repository demonstrates how to bridge the gap between **Oracle Enterprise Performance Management (EPM)** and **Advanced Data Science**. Using Python-based Machine Learning, we extend standard financial planning with predictive "Estimate at Completion" (EAC) and automated project risk scoring.

## 🧠 Business Problem
Standard EPM systems often rely on historical variance (Actuals vs. Budget). This project introduces:
1. **Predictive Risk Scoring:** Identifying "Behind" projects before they impact the bottom line.
2. **Cost Forecasting:** Using Random Forest Regression to predict final costs based on current productivity.
3. **Audit Automation:** Using Anomaly Detection (Isolation Forest) to flag data entry errors or fraud.

## 🛠️ Tech Stack
- **Languages:** Python 3.x
- **Libraries:** Scikit-Learn, Pandas, Numpy, Matplotlib
- **Target Integration:** Oracle EPM Cloud (via BYOML/PMML)

## 📊 Key Insights from Model
* **Planned Duration** was identified as the #1 driver for project delays.
* **Anomaly Detection** flagged 5% of entries as "Statistical Outliers" for internal audit.

## 📁 Repository Structure
* `EPM.ipynb`: Full exploratory data analysis and model training.
* `Project_Management.csv`: Raw project execution data.
* `Senior_EPM_ML_Analysis.csv`: Final output with risk scores for EPM upload.
* `requirements.txt`: Necessary Python dependencies.

## 🚀 How to Run
1. Clone the repo: `git clone https://github.com/YourUsername/EPM-Predictive-ML.git`
2. Install dependencies: `pip install -r requirements.txt`
3. Run the notebook or script to generate `EPM_Smart_Insights.csv`.