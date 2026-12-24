# 🚗 In-Vehicle Coupon Acceptance Prediction

A machine learning project that analyzes survey data on in-vehicle coupon recommendations to identify which factors influence whether a driver accepts a coupon, and builds classification models to predict acceptance.

---

## 📁 Project Structure

```
In-Vehicle-Coupon-Acceptance-Prediction/
│
├── In-Vehicle Coupon Recommendation.ipynb                # Main notebook: cleaning, ML models & evaluation
├── In-Vehicle Coupon Acceptance Prediction Report.docx   # Full project report
├── in-vehicle-coupon-recommendation.csv                  # Dataset
└── README.md                                             # Project documentation
```

---

## 📊 Dataset

The **In-Vehicle Coupon Recommendation** dataset comes from the UCI Machine Learning Repository and was collected through a survey on Amazon Mechanical Turk. It has 12,684 records and 26 columns (12,610 records after removing duplicates).

| Column(s) | Description |
|-----------|-------------|
| `destination`, `passanger`, `weather`, `temperature`, `time` | Driving context |
| `coupon`, `expiration` | Coupon type and validity period |
| `gender`, `age`, `maritalStatus`, `has_children` | Demographics |
| `education`, `occupation`, `income` | Socioeconomic background |
| `car` | Vehicle type (removed, about 99% missing) |
| `Bar`, `CoffeeHouse`, `CarryAway`, `RestaurantLessThan20`, `Restaurant20To50` | Monthly visit frequency |
| `toCoupon_GEQ5min`, `toCoupon_GEQ15min`, `toCoupon_GEQ25min` | Driving time to the coupon venue |
| `direction_same`, `direction_opp` | Whether the venue is in the same or opposite direction |
| `Y` | Coupon accepted (1) or rejected (0) — **target variable** |

> `passanger` is spelled this way in the original dataset.

---

## 🔍 Project Overview

### Data Preprocessing
- Removal of the `car` column
- Remaining missing values filled with `Unknown`
- Removal of duplicate records
- Label encoding of categorical variables
- 80/20 stratified train-test split

### Anomaly and Descriptive Analysis
- Missing values in the `car` variable
- Visit frequency across bars, coffee houses, carry-out and restaurants
- Effect of context, such as passenger type and travel time, on acceptance

### Classification Models
- Logistic Regression
- Decision Tree
- Random Forest
- K-Nearest Neighbours (KNN)
- XGBoost

---

## 📈 Results

| Model               | Accuracy | Precision | Recall | F1-score |
|---------------------|----------|-----------|--------|----------|
| Logistic Regression | 0.60     | 0.63      | 0.73   | 0.68     |
| Decision Tree       | 0.67     | 0.71      | 0.71   | 0.71     |
| Random Forest       | 0.74     | 0.75      | 0.81   | 0.78     |
| KNN                 | 0.63     | 0.66      | 0.70   | 0.68     |
| **XGBoost**         | **0.76** | **0.78**  | **0.82** | **0.80** |

**XGBoost** performed best, correctly classifying 1,923 of 2,522 test records.

### Key Findings
- About **57%** of coupons were accepted.
- **Coupon type** was the most important feature in the Random Forest model.
- Occupation, income, age, education and visit habits were also among the top 10 features.
- Acceptance was higher when travelling with friends and lower when the venue was more than 25 minutes away.

---

## 🚀 Getting Started

The notebook is written for **Google Colab**.

1. Open `In-Vehicle Coupon Recommendation.ipynb` in Google Colab.
2. Run the first cell and upload `in-vehicle-coupon-recommendation.csv` when prompted.
3. Run the remaining cells.

---

## 🛠️ Tech Stack

| Tool                 | Purpose                     |
|----------------------|-----------------------------|
| Python               | Core language               |
| pandas / NumPy       | Data loading & manipulation |
| matplotlib / seaborn | Data visualizations         |
| scikit-learn         | ML models & evaluation      |
| XGBoost              | Gradient boosting model     |
| Google Colab         | Development environment     |

