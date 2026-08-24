# 💳 Credit Scoring Model

## 🎯 Objective
To build a machine learning model that predicts whether a customer is likely to face serious financial delinquency based on historical financial and credit-related information.

---

## 📊 Dataset Used
- **Dataset:** Credit Scoring Dataset (`cs-training.csv`)
- **Source:** Kaggle / Credit Risk Dataset
- **Description:**
  The dataset contains customer financial records including:
  - Monthly Income
  - Debt Ratio
  - Number of Late Payments
  - Credit Utilization
  - Age
  - Number of Dependents
  - Revolving Credit Balance
  - Target variable indicating credit risk

---

## ⚙️ Steps Performed

### 🔹 Data Loading & Exploration
- Loaded dataset using pandas
- Checked:
  - Dataset shape
  - Column names
  - Missing values
  - Statistical summary

---

### 🔹 Data Cleaning
- Handled missing values using median imputation
- Verified dataset consistency after cleaning

---

### 🔹 Feature Engineering
Created additional useful features such as:
- **DebtIncomeRatio**
- **TotalLatePayments**

These features improve the model’s ability to detect risky customers.

---

### 🔹 Data Visualization
- Histograms for feature distributions
- Correlation heatmap
- Box plots for outlier detection
- Count plots for target distribution

---

### 🔹 Data Preprocessing
- Feature scaling using StandardScaler
- Train-test split for model evaluation

---

## 🤖 Models Applied
The project applies machine learning classification techniques for credit risk prediction, including:
- Logistic Regression
- Random Forest Classifier
- Other classification approaches (if applicable)

---

## 📈 Model Evaluation
### Metrics Used:
- Accuracy Score
- Confusion Matrix
- Classification Report
- ROC-AUC Score

### Key Findings:
- Engineered features improved prediction performance
- Models successfully identified high-risk customers
- Random Forest generally performed better due to handling complex relationships

---

## 📊 Visualizations Included
- Correlation Heatmap
- Distribution Plots
- Outlier Detection Boxplots
- Model Evaluation Charts

---

## 🛠️ Tools & Libraries
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## 📂 Project Structure
credit_scoring_model/
│── Credit Scoring.ipynb
│── README.md

---

## 🚀 Conclusion
This project demonstrates how machine learning can be used in financial risk analysis to evaluate customer creditworthiness and identify potential defaulters effectively.
