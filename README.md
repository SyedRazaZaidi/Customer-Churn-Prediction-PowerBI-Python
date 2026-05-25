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

<img width="1920" height="1030" alt="image" src="https://github.com/user-attachments/assets/2c4fc8a8-8956-4342-a515-23494858329f" />


## 2. Machine Learning & Predictive Analytics
Utilizing an AI-driven Key Influencers model to determine the exact factors driving customer departure, validated against programmatic Kernel Density Estimate (KDE) models.

<img width="1920" height="1030" alt="image" src="https://github.com/user-attachments/assets/75788f0c-b688-4788-bf68-5ab9a6d88448" />


## 3. Detailed Customer Ledger
An actionable, row-by-row matrix allowing customer success teams to identify at-risk clients by their specific ID and demographic breakdown.

<img width="1920" height="1028" alt="image" src="https://github.com/user-attachments/assets/792b6ed1-6a31-4a2a-b142-275616d6ea9e" />


## Strategic Insights Discovered
1.  **The Contract Vulnerability:** The vast majority of churn originates from month-to-month contracts. Securing users into 1-year terms drastically reduces departure rates.
2.  **The Danger Zone:** Advanced statistical density curves prove that if a customer is going to leave, they are mathematically most likely to do so within the first 5 to 10 months of their lifecycle.
3.  **Cost vs. Loyalty:** Once a customer surpasses the 50-month tenure mark, they become highly unlikely to leave, regardless of their monthly charges.

<img width="580" height="607" alt="image" src="https://github.com/user-attachments/assets/b6e817d0-b58f-436e-97e1-2ce860ed34d3" />

<img width="956" height="618" alt="image" src="https://github.com/user-attachments/assets/ddf5ee7c-e1c5-40c7-876b-d6b99d887d86" />

<img width="951" height="616" alt="image" src="https://github.com/user-attachments/assets/151af02f-f42c-4c78-aef5-561169f34c78" />

<img width="963" height="613" alt="image" src="https://github.com/user-attachments/assets/4a903c56-fe55-4f9d-a836-21eb7c187df7" />

## Project Files
* `Assignment4_L1F23BSAI0011.pbix`: The complete Power BI source file.
* `Assignment4_Report.pdf`: The detailed 6-page project documentation and analysis report.
* `Churn_Visualizations.ipynb`: The Jupyter Notebook containing the Python code used for programmatic validation.
* `WA_Fn-UseC_-Telco-Customer-Churn.csv`: The raw dataset.
