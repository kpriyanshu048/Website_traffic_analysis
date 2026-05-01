# 🌐 Website Traffic Analysis & Conversion Prediction

## 📌 Project Overview

This project analyzes website user behavior and predicts **conversion rate** using machine learning models.
The goal is to understand which factors drive user engagement and conversions.

---

## 🎯 Objectives

* Analyze user interaction data (page views, session duration, etc.)
* Identify key factors influencing conversions
* Build predictive models for conversion rate
* Compare multiple ML algorithms

---

## 📊 Dataset Features

* Page Views
* Session Duration
* Bounce Rate
* Traffic Source
* Time on Page
* Previous Visits
* Conversion Rate (Target)

---

## 🧹 Data Preprocessing

* Handled missing values and infinite values
* Feature scaling using StandardScaler / MinMaxScaler
* One-hot encoding for categorical features
* Feature engineering for better model performance

---

## 🤖 Models Used

* Ridge Regression
* Lasso Regression
* Random Forest Regressor ⭐
* Gradient Boosting Regressor ⭐
* XGBoost
* Support Vector Regressor

---

## 📈 Model Performance

| Model             | R² Score | MAPE   |
| ----------------- | -------- | ------ |
| Random Forest     | ~0.18    | ~2.5%  |
| Gradient Boosting | ~0.19    | ~2.58% |
| XGBoost           | ~0.16    | ~2.55% |
| Ridge             | ~0.10    | ~3.5%  |
| SVR               | Poor     | 31%    |

---

## 🏆 Final Model

**Random Forest Regressor** selected based on:

* Best balance of accuracy and stability
* Lowest prediction error
* Strong handling of non-linear relationships

---

## 📊 Key Insights

* Session Duration and Page Views are top predictors
* Higher engagement → higher conversion probability
* Tree-based models outperform linear models

---

## 📉 Evaluation Metrics

* R² Score
* MSE, RMSE
* MAE
* MAPE

---

## 📌 Visualizations

* Correlation Heatmap
* Feature Importance Plot
* Residual Analysis
* Learning Curve

---

## 🚀 Future Improvements

* Hyperparameter tuning (GridSearchCV)
* Add seasonal/campaign data
* Deploy as real-time prediction system

---

## 🛠 Tech Stack

* Python
* Pandas, NumPy
* Scikit-learn
* Matplotlib, Seaborn

---

## 📁 Project Structure

```
├── data/
├── notebook/
├── model/
├── README.md
```

---

## 🙌 Conclusion

This project demonstrates how machine learning can be used to **predict user behavior and optimize website performance**.
