# 🏦 Credit Risk Prediction – Bank GoodCredit

## 📌 Project Overview

Credit Risk Prediction is a Machine Learning project designed to identify customers who may have a bad credit history or payment default risk.

The project uses customer demographics, account information, payment history, and credit enquiry data to predict credit risk.

The main objective is to help financial institutions evaluate customer creditworthiness and make better lending decisions.

**Project Reference:** PM-PR-0015  
**Domain:** Banking – Risk Analytics  
**Target Variable:** `Bad_label`

- 0 = Good Credit History
- 1 = Bad Credit History / 30+ DPD Bucket

## 🎯 Project Objectives

- Analyze customer credit information.
- Perform data cleaning and preprocessing.
- Combine multiple datasets.
- Create customer-level features.
- Perform Exploratory Data Analysis (EDA).
- Build a Machine Learning classification model.
- Evaluate model performance using Gini and ROC-AUC.
- Perform decile rank ordering.
- Identify important features affecting credit risk.

## 📂 Dataset Information

The project uses three datasets:

| Dataset | Description | Records |
|---|---|---:|
| Cust_Account | Account and payment history | 186,329 |
| Cust_Enquiry | Historical credit enquiries | 413,188 |
| Cust_Demographics | Customer-level information and target | 23,896 |

**Total Customers:** 23,896

**Target Variable Distribution:**

| Category | Customers | Percentage |
|---|---:|---:|
| Good Credit (0) | 22,892 | 95.8% |
| Bad Credit (1) | 1,004 | 4.2% |

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## ⚙️ Project Workflow

1. Import Required Libraries
2. Load Datasets
3. Understand Data Structure
4. Data Cleaning
5. Target Variable Analysis
6. Feature Engineering
7. Merge Multiple Datasets
8. Exploratory Data Analysis
9. Missing Value Treatment
10. Feature Selection
11. Train-Test Split
12. Machine Learning Model Building
13. Model Evaluation
14. Gini Calculation
15. Decile Rank Ordering
16. Feature Importance Analysis
17. Model Saving

## 🔍 Feature Engineering

The three datasets were combined using `customer_no`.

Customer-level features were created by aggregating account and enquiry information.

Examples:

- Account record count
- Average current balance
- Credit limit sum
- Cash limit sum
- Average enquiry amount
- Total enquiry amount
- Number of credit enquiries
- Enquiries in the last 90 days
- Enquiries in the last 365 days

## 🤖 Machine Learning Algorithm

**Random Forest Classifier**

Random Forest was used to predict whether a customer belongs to the good-credit or bad-credit category.

### Model Configuration

- Algorithm: Random Forest Classifier
- Train-Test Split: 80:20
- Training Records: 19,116
- Testing Records: 4,780
- Stratified Sampling: Yes

## 📊 Model Evaluation Results

| Evaluation Metric | Result |
|---|---:|
| ROC-AUC | 0.6810 |
| Gini Coefficient | 0.3620 |
| Gini Percentage | 36.20% |
| Average Precision | 0.0780 |
| Test Records | 4,780 |

**Business Case Benchmark Gini:** 37.9%

**Achieved Gini:** 36.20%

The model achieved a Gini coefficient of 36.20%, which is slightly below the business-case benchmark of 37.9%.

## 📈 Decile Rank Ordering

Decile analysis was performed to understand how effectively the model ranks customers according to predicted credit risk.

| Decile | Bad Customer Rate |
|---|---:|
| 1 | 1.05% |
| 2 | 1.46% |
| 3 | 2.51% |
| 4 | 2.51% |
| 5 | 2.51% |
| 6 | 4.18% |
| 7 | 4.39% |
| 8 | 6.28% |
| 9 | 8.16% |
| 10 | 9.00% |

The bad customer rate generally increases toward the higher-risk deciles, indicating that the model provides useful risk-ranking information.

## ⭐ Feature Importance

Permutation importance was used to identify important features.

Some of the important features include:

- feature_7
- acct_cashlimit_sum
- feature_3
- acct_creditlimit_sum
- acct_type_mode
- feature_50
- feature_53
- acct_record_count

These features contributed to the model's ability to rank customers by credit risk.

## 💻 Installation and Execution

### Step 1: Clone Repository

```bash
git clone https://github.com/your-username/Bank-GoodCredit-Credit-Risk-Prediction.git
```

### Step 2: Navigate to Project Folder

```bash
cd Bank-GoodCredit-Credit-Risk-Prediction
```

### Step 3: Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn joblib jupyter
```

### Step 4: Add Dataset Files

Place the three datasets in the project folder.

- Cust_Account
- Cust_Enquiry
- Cust_Demographics

**Note:** Although the supplied files have `.xls` extensions, they contain CSV-formatted data and should be loaded using `pd.read_csv()`.

### Step 5: Run Jupyter Notebook

```bash
jupyter notebook
```

Open `Bank good credits.ipynb` and execute all cells.

## 📁 Project Structure

```text
Bank-GoodCredit-Credit-Risk-Prediction/
│
├── Bank good credits.ipynb
│
├── data/
│   ├── Cust_Account.xls
│   ├── Cust_Enquiry.xls
│   └── Cust_Demographics.xls
│
├── outputs/
│   ├── credit_risk_random_forest_pipeline.pkl
│   ├── model_evaluation.csv
│   └── rank_ordering_deciles.csv
│
├── requirements.txt
│
└── README.md
```

## 🚀 Future Improvements

- Improve model performance.
- Handle class imbalance.
- Experiment with XGBoost and LightGBM.
- Perform hyperparameter tuning.
- Improve bad-customer detection.
- Optimize Gini coefficient.
- Develop a credit risk prediction dashboard.

## 📝 Conclusion

This project demonstrates how Machine Learning can be applied to banking risk analytics.

Three datasets were combined to create customer-level features and predict credit risk.

The Random Forest model achieved a ROC-AUC of 0.6810 and a Gini coefficient of 36.20%.

Decile analysis showed that higher-risk groups generally had higher bad-customer rates.

The project provides practical experience in data preprocessing, feature engineering, classification, model evaluation, and credit risk analysis.

