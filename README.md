# 🛒 Supermarket Loyalty Program - Spend Prediction

<div align="center">

![License](https://img.shields.io/badge/License-MIT-green.svg)
![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen.svg)

*Predictive analytics for optimizing customer loyalty program rewards*

</div>

---

## 📋 Overview

This project develops a machine learning model to predict customer spending in **International Essentials**' loyalty program. By accurately forecasting customer spending, the supermarket can:

- 📊 Estimate annual reward program costs
- 💰 Optimize profit predictions for the end of year
- 🎯 Identify high-value customer segments
- 📈 Improve business planning and decision-making

---

## 🎯 Project Objectives

1. **Data Cleaning & Validation** - Ensure data quality and handle missing values according to business rules
2. **Exploratory Analysis** - Investigate the relationship between loyalty tenure and spending patterns
3. **Baseline Model** - Develop a linear regression model as a performance baseline
4. **Advanced Model** - Implement a random forest model for comparison and improved predictions

---

## 📁 Dataset Description

### Source Files

| File | Purpose | Records |
|------|---------|---------|
| `loyalty.csv` | Raw customer loyalty data | - |
| `train.csv` | Training dataset for model development | ~400 customers |
| `test.csv` | Test dataset for model evaluation | ~400 customers |

### Features

| Feature | Type | Description |
|---------|------|-------------|
| `customer_id` | Identifier | Unique customer identifier |
| `spend` | Continuous | Total annual spending (target variable) |
| `first_month` | Continuous | Amount spent in first month (USD) |
| `items_in_first_month` | Discrete | Number of items purchased in first month |
| `region` | Categorical | Geographic region (Americas, Asia/Pacific, Europe, Middle East/Africa) |
| `loyalty_years` | Ordinal | Program tenure (0-1, 1-3, 3-5, 5-10, 10+) |
| `joining_month` | Categorical | Month of loyalty program enrollment |
| `promotion` | Binary | Enrolled via promotional campaign (Yes/No) |

---

## 🔧 Technical Stack

- **Python 3.8+**
- **Data Processing**: pandas, NumPy
- **Machine Learning**: scikit-learn
- **Modeling**: Linear Regression, Random Forest Regressor

---

## 📊 Data Cleaning Process

The data cleaning pipeline ensures all values meet business requirements:

### Cleaning Rules Applied

```python
✓ spend: Missing values → 0, clipped to positive values
✓ first_month: Handle non-numeric values, missing → 0
✓ items_in_first_month: Missing → 0, convert to integer
✓ region: Validate against 4 regions, invalid → "Unknown"
✓ loyalty_years: Validate against 5 categories, ordered categorical
✓ joining_month: Validate against 12 months, invalid → "Unknown"
✓ promotion: Binary validation (Yes/No), missing → "No"
```

---

## 🤖 Models

### Model 1: Baseline - Linear Regression

A straightforward linear regression model serving as performance baseline.

**Approach:**
- One-hot encoding of categorical variables
- Linear relationship between features and spending
- Simple, interpretable predictions

### Model 2: Advanced - Random Forest Regressor

An ensemble method capturing non-linear patterns and feature interactions.

**Approach:**
- Multiple decision trees with bootstrap aggregating
- Captures complex spending patterns
- Feature importance analysis capabilities
- Enhanced prediction accuracy

---

## 📈 Key Findings

### Loyalty Tenure Impact

Analysis shows the relationship between customer loyalty tenure and spending:

```
Loyalty Years  │  Avg Spend  │  Variance
───────────────┼─────────────┼──────────
    0-1        │   ~$80      │  High
    1-3        │   ~$76      │  High
    3-5        │  ~$141      │  Moderate
    5-10       │  ~$137      │  Moderate
    10+        │  ~$129      │  Moderate
```

**Insight**: Longer-tenured customers (3+ years) spend significantly more than new members, validating the team's hypothesis about loyalty tenure as a key spending driver.

---

## 🚀 Usage

### 1. Data Cleaning

```python
import pandas as pd

# Load and clean data
df = pd.read_csv('loyalty.csv')
# Apply cleaning transformations
clean_data = df  # Output dataframe
```

### 2. Training the Baseline Model

```python
from sklearn.linear_model import LinearRegression

train = pd.read_csv('train.csv')
test = pd.read_csv('test.csv')

# Prepare features
X_train = train.drop(columns=['spend'])
y_train = train['spend']

# Encode and train
X_train_encoded = pd.get_dummies(X_train)
model = LinearRegression()
model.fit(X_train_encoded, y_train)

# Predict
predictions = model.predict(test_encoded)
```

### 3. Training the Advanced Model

```python
from sklearn.ensemble import RandomForestRegressor

# Train random forest
model = RandomForestRegressor(n_estimators=100, random_state=42)
model.fit(X_train_encoded, y_train)

# Generate predictions
predictions = model.predict(test_encoded)
```

---

## 📊 Output Files

- `base_result`: Linear regression predictions with customer IDs
- `compare_result`: Random forest predictions with customer IDs
- `spend_by_years`: Analysis of average spend and variance by loyalty tenure

---

## ✨ Key Features

- ✅ Comprehensive data validation pipeline
- ✅ Dual model comparison (baseline vs. advanced)
- ✅ Categorical variable handling via one-hot encoding
- ✅ Missing value imputation following business rules
- ✅ Production-ready prediction framework

---

## 📝 Project Tasks

| Task | Objective | Output |
|------|-----------|--------|
| 1 | Data Cleaning | `clean_data` dataframe |
| 2 | Spend Analysis | `spend_by_years` analysis table |
| 3 | Baseline Model | `base_result` predictions (Linear Regression) |
| 4 | Advanced Model | `compare_result` predictions (Random Forest) |

---

## 🎓 Learning Outcomes

This project demonstrates:

- **Data Cleaning**: Handling missing values and data validation
- **Exploratory Data Analysis**: Understanding spending patterns
- **Feature Engineering**: Encoding categorical variables
- **Model Development**: Building and comparing predictive models
- **Business Analytics**: Translating technical results to business insights

---

## 📚 Dependencies

```
pandas >= 1.0.0
numpy >= 1.18.0
scikit-learn >= 0.24.0
```

Install dependencies:
```bash
pip install pandas numpy scikit-learn
```

---

## 🏆 Model Performance Considerations

- **Baseline Model**: Fast, interpretable, provides actionable feature coefficients
- **Advanced Model**: Better captures non-linear patterns, handles feature interactions
- **Recommendation**: Use ensemble results or weighted predictions for production deployment

---

## 📝 Notes

- All monetary values are in USD with two decimal places precision
- Categorical variables are one-hot encoded before model training
- Column alignment is ensured between training and test datasets
- Predictions should be reviewed for business reasonableness before use

---

## 👤 Author

Okore-Kalu Jessica
@ DataCamp - Data Scientist Associate Track

---

## 📄 License

This project is provided for educational purposes.

---

<div align="center">

**Made with ❤️ for Data Science Learning**

</div>
