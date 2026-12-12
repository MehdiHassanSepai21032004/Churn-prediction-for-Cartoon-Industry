# Anime Customer Churn Prediction Using Support Vector Machine (SVM)

## 📌 Project Overview

This project focuses on predicting customer churn in an anime streaming platform using Machine Learning. The objective is to identify customers who are likely to discontinue their subscriptions based on their subscription history, spending behaviour, viewing activity, complaints, and engagement patterns.

A **Support Vector Machine (SVM)** classification algorithm is implemented to classify customers into two categories:

- **0 – Not Churn:** Customers who continue using the platform.
- **1 – Churn:** Customers who discontinue the platform.

The project demonstrates a basic end-to-end Machine Learning workflow, including data preprocessing, exploratory data visualization, model training, prediction, and performance evaluation.

## 🎯 Project Objectives

- Analyze customer subscription and engagement behaviour.
- Explore the relationship between customer complaints, monthly spending, and churn.
- Preprocess categorical variables for Machine Learning.
- Develop an SVM classification model for churn prediction.
- Evaluate model performance using accuracy and a confusion matrix.
- Understand customer characteristics associated with subscription cancellation.

## 📂 Dataset Description

The project uses the `anime_churn_dataset.csv` dataset.

**Dataset information:**

| Description | Value |
|---|---:|
| Total observations | 3,000 |
| Total features | 7 |
| Target variable | Churn |
| Total columns | 8 |
| Missing values | 0 |
| Duplicate records | 0 |

### Features Description

| Feature | Description |
|---|---|
| `Tenure_Months` | Number of months a customer has subscribed to the platform. |
| `Monthly_spend` | Monthly expenditure of a customer. |
| `Complaint_Count` | Number of complaints submitted by a customer. |
| `Contract_Type` | Customer subscription contract category. |
| `Watch_Hours_Weekly` | Total anime watching hours per week. |
| `Days_Since_Last_Login` | Number of days since the customer's last login. |
| `Simulcast_Shows_Watched` | Number of simulcast shows watched by a customer. |
| `Churn` | Target variable indicating whether a customer has churned. |

### Target Variable Distribution

| Class | Description | Records | Percentage |
|---|---|---:|---:|
| 0 | Not Churn | 1,775 | 59.17% |
| 1 | Churn | 1,225 | 40.83% |
| **Total** | | **3,000** | **100%** |

## 🛠️ Technologies and Libraries

The following technologies and Python libraries are used:

- **Python** – Programming language.
- **Pandas** – Data manipulation and analysis.
- **Matplotlib** – Data visualization.
- **Seaborn** – Statistical visualization.
- **Scikit-learn** – Machine Learning model development and evaluation.

## ⚙️ Machine Learning Workflow

The project follows these steps:

### 1. Data Loading
Import the dataset using Pandas and inspect the first few observations.

### 2. Exploratory Data Analysis (EDA)
Separate churned and non-churned customers and visualize the relationship between complaint count and monthly spending using scatter plots.

### 3. Feature Selection
Separate the independent variables (X) and dependent variable (y).

- X: Customer characteristics and behavioural features.
- y: Churn status.

### 4. Data Preprocessing
Convert categorical variables into numerical representations using Pandas `get_dummies()`.

### 5. Train-Test Split
Divide the dataset into:

- 80% training data.
- 20% testing data.

The random state is set to 42 to ensure reproducibility.

### 6. Model Development
Implement the Support Vector Classifier (`SVC`) from Scikit-learn.

### 7. Model Training
Train the SVM model using the training dataset.

### 8. Prediction
Predict customer churn on the testing dataset.

### 9. Model Evaluation
Evaluate the classification model using:

- Accuracy score.
- Confusion matrix.
- Confusion matrix heatmap.

## 🤖 Algorithm: Support Vector Machine (SVM)

Support Vector Machine is a supervised Machine Learning algorithm commonly used for classification and regression tasks.

In this project, SVM identifies an optimal decision boundary (hyperplane) that separates churned and non-churned customers based on their behavioural and subscription characteristics.

The default `SVC()` implementation in Scikit-learn uses the RBF kernel.

## 📊 Model Evaluation

The model is evaluated using the following metrics:

**1. Accuracy:** Measures the proportion of correctly classified customers.

**2. Confusion Matrix:** Shows the number of correct and incorrect predictions for both churn classes.

**3. Precision:** Measures how many customers predicted as churned actually churned.

**4. Recall:** Measures how many actual churned customers were correctly identified.

**5. F1-Score:** Represents the harmonic mean of precision and recall.

The confusion matrix is visualized using Seaborn's heatmap for better interpretation of classification performance.

## 💻 Installation and Execution

### Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/anime-customer-churn-prediction.git
```

### Step 2: Navigate to the Project Directory

```bash
cd anime-customer-churn-prediction
```

### Step 3: Install Required Libraries

```bash
pip install pandas matplotlib seaborn scikit-learn
```

### Step 4: Run the Python Script or Jupyter Notebook

Update the dataset file path in the code and execute the notebook or Python script.

```python
dataset = pd.read_csv("anime_churn_dataset.csv")
```

## 📁 Project Structure

```text
anime-customer-churn-prediction/
│
├── anime_churn_dataset.csv
│
├── anime_churn_prediction.ipynb
│
├── README.md
│
└── requirements.txt
```

*Note: Adjust the filenames according to the files included in your GitHub repository.*

## 🔍 Potential Applications

- Identifying customers at risk of subscription cancellation.
- Understanding customer engagement patterns.
- Analyzing the influence of complaints on customer retention.
- Supporting data-driven customer retention strategies.
- Improving subscription services through predictive analytics.

## 🚀 Future Improvements

The project can be extended through:

- Feature scaling using StandardScaler.
- Hyperparameter optimization using GridSearchCV.
- Cross-validation for robust model evaluation.
- Class imbalance analysis and appropriate handling.
- Comparison with Logistic Regression, Decision Tree, Random Forest, and XGBoost.
- ROC curve and AUC analysis.
- Feature importance and explainability analysis.
- Development of a customer churn prediction dashboard.

## 👨‍💻 Author

**Mehdi Hassan Sepai**

Interested in Data Science, Machine Learning, Data Analytics, and Geospatial Technologies.

## 📜 License

This project is intended for educational and research purposes. Add an appropriate open-source license if you wish to permit reuse and redistribution.

---

**Keywords:** Machine Learning | Customer Churn Prediction | Anime Streaming | Support Vector Machine | SVM | Python | Scikit-learn | Classification | Data Analysis | Data Visualization
