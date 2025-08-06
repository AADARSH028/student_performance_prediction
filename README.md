# 🧠 Student Performance Prediction 📊

Welcome to the **Student Performance Prediction** project!  
This notebook explores how student academic data can be used to predict whether a student will **pass or fail** using logistic regression.

---

## 📂 Dataset Overview

The dataset contains **708 student records** with features like:
- 👤 Gender
- ⏱ Study Hours per Week
- 📈 Attendance Rate
- 📝 Past Exam Scores
- 🎓 Parental Education Level
- 🌐 Internet Access at Home
- 🎭 Extracurricular Activities
- 🧪 Final Exam Score
- ✅ Pass/Fail Result (Target)

---

## 🔍 Exploratory Data Analysis (EDA)

- ✅ No null values were found.
- 📊 Distributions were explored using histograms and boxplots.
- 📌 Insights:
  - Higher attendance and study hours tend to improve exam scores.
  - Final exam scores align closely with past exam performances.

---

## 🛠 Preprocessing

- 🔄 OneHotEncoding & Label Mapping
- 🎯 Target: `Pass_Fail` (mapped as 1 for pass, 0 for fail)
- ⚖️ Feature Scaling: StandardScaler used on numerical features

---

## 🤖 Model: Logistic Regression

- 📌 Split: 80% Training, 20% Testing
- 🧠 Algorithm: `LogisticRegression` from `sklearn`
- 🔎 Metrics:
  - **Accuracy**: 99.29%
  - **Precision**: 98.6%+
  - **Recall**: 100%
  - ✅ F1-Score: ~99.3%
- 📉 Confusion Matrix:
  - Excellent classification with only 1 incorrect prediction!

---

## 📈 Visuals Used

- 📦 Boxplots for outlier detection
- 📉 Histograms for feature distributions
- 🔥 Pairplot for feature relationships
- 🔷 Confusion matrix heatmap for classification visualization

---

## 🎓 Conclusion

✅ A highly accurate model was built to predict student performance.  
🧪 Logistic Regression proved to be a robust and interpretable model for binary classification in this case.

---



📌 **Author**: *Adarsh Kumar*  
📅 **Date**: *August 2025*
