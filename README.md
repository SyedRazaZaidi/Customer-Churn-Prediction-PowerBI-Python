# Customer-Churn-Prediction-PowerBI-Python
An end-to-end business intelligence and machine learning project predicting customer churn using Power BI, DAX, and Python.

## Customer Insight & Churn Prediction Dashboard 📊🤖

## Project Overview
Acquiring new customers is significantly more expensive than retaining existing ones. This project presents a data-driven Power BI dashboard designed to assist executive management in strategic decision-making. By integrating a predictive machine learning model with business intelligence visuals, this solution not only analyzes historical churn data but actively predicts which customers are at the highest risk of leaving.

Validation of the BI insights was conducted programmatically using Python to generate advanced statistical density and distribution models.

## Tech Stack Used
* **Business Intelligence:** Power BI, Power Query
* **Data Modeling:** Star Schema, Custom DAX Measures
* **Machine Learning / AI:** Power BI Native Key Influencers Model
* **Programmatic Analytics:** Python, Pandas, Matplotlib, Seaborn

## 1. Executive Dashboard
This high-level view tracks $456K+ in monthly revenue across 7,000 active customers, highlighting vulnerable revenue streams tied to month-to-month contracts.

<img width="587" height="617" alt="image" src="https://github.com/user-attachments/assets/e399309c-6f87-4e58-97f2-aa5149bb1af2" />


## 2. Machine Learning & Predictive Analytics
Utilizing an AI-driven Key Influencers model to determine the exact factors driving customer departure, validated against programmatic Kernel Density Estimate (KDE) models.

<img width="958" height="614" alt="image" src="https://github.com/user-attachments/assets/b0add55c-c419-410d-aaf3-21cfdd116ce8" />


## 3. Detailed Customer Ledger
An actionable, row-by-row matrix allowing customer success teams to identify at-risk clients by their specific ID and demographic breakdown.

<img width="951" height="614" alt="image" src="https://github.com/user-attachments/assets/bf18c9a3-27eb-47c5-8803-2c913df9231c" />


## Strategic Insights Discovered
1.  **The Contract Vulnerability:** The vast majority of churn originates from month-to-month contracts. Securing users into 1-year terms drastically reduces departure rates.
2.  **The Danger Zone:** Advanced statistical density curves prove that if a customer is going to leave, they are mathematically most likely to do so within the first 5 to 10 months of their lifecycle.
3.  **Cost vs. Loyalty:** Once a customer surpasses the 50-month tenure mark, they become highly unlikely to leave, regardless of their monthly charges.

<img width="963" height="614" alt="image" src="https://github.com/user-attachments/assets/7c98a778-f06c-4415-b88b-6d514f4b7a19" />


## Project Files
* `Assignment4_L1F23BSAI0011.pbix`: The complete Power BI source file.
* `Assignment4_Report.pdf`: The detailed 6-page project documentation and analysis report.
* `Churn_Visualizations.ipynb`: The Jupyter Notebook containing the Python code used for programmatic validation.
* `WA_Fn-UseC_-Telco-Customer-Churn.csv`: The raw dataset.
