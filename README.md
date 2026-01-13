# 👥 Human Resources Analytics (Employee Attrition)

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Scikit-Learn](https://img.shields.io/badge/ML-Logistic_Regression-orange)
![Seaborn](https://img.shields.io/badge/Visualization-Seaborn-green)

## 📌 Project Overview
This project applies **Data Science and Machine Learning** to Human Resources data to predict **Employee Attrition**. By analyzing factors such as age, salary, job satisfaction, and years at the company, we can identify which employees are at risk of leaving.

**The Business Value:**
Hiring and training new employees is expensive. By accurately predicting attrition, HR departments can take proactive measures (e.g., retention bonuses, role changes) to retain top talent and reduce turnover costs.

## 📊 Dataset Features
The dataset (`Human_Resources.csv`) includes 35 features for each employee, including:
* **Attrition:** Yes/No (Target Variable).
* **Demographics:** Age, Gender, Marital Status.
* **Job Info:** Department, Job Role, Business Travel.
* **Compensation:** Monthly Income, Percent Salary Hike, Stock Option Level.
* **Satisfaction:** Job Satisfaction, Environment Satisfaction, Work-Life Balance.

## 🛠️ Methodology
1.  **Exploratory Data Analysis (EDA):**
    * **Attrition vs. Age:** Observed that younger employees are more likely to leave.
    * **Income Analysis:** Lower monthly income correlates with higher attrition rates.
    * **Department Split:** Sales and R&D departments showed distinct turnover patterns.
2.  **Data Preprocessing:**
    * **Encoding:** Converted categorical variables (Business Travel, Department) using One-Hot Encoding.
    * **Scaling:** Normalized numerical features using `MinMaxScaler` for better model performance.
3.  **Modeling:**
    * Trained a **Logistic Regression** classifier (and/or Random Forest) to predict the 'Attrition' class.
    * Handled class imbalance (since fewer people leave than stay) to ensure the model didn't just guess "No" every time.
4.  **Evaluation:**
    * Evaluated performance using **Precision**, **Recall**, and the **Confusion Matrix**.

## 📷 Visualizations
*(Plots from the analysis)*
![Correlation Heatmap](images/visualisations/heatmap.png)
![Attrition by Age](![images/age_dist.png](<images/visualisations/subplot countplot.png>))

## 🚀 How to Run Locally

1.  **Clone the repository**
    ```bash
    git clone [https://github.com/KSAahil/human-resources-analytics.git](https://github.com/KSAahil/human-resources-analytics.git)
    cd human-resources-analytics
    ```

2.  **Install dependencies**
    ```bash
    pip install -r requirements.txt
    ```

3.  **Launch Jupyter Notebook**
    ```bash
    jupyter notebook notebooks/attrition_analysis.ipynb
    ```

## 📂 Directory Structure
```text
├── data/               # Dataset (Human_Resources.csv)
├── notebooks/          # Analysis Notebook
├── images/             # Visualizations
├── requirements.txt    # Dependencies
└── README.md           # Documentation