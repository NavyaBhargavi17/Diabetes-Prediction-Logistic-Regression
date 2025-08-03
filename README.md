# 🩺 Diabetes Prediction using Logistic Regression

This project uses the **Pima Indians Diabetes dataset** to train a **Logistic Regression model** that predicts whether a patient is diabetic based on medical attributes.

---

## 📌 Problem Statement

Can we build a Machine Learning model to predict if a patient is diabetic using features like glucose level, BMI, insulin, and age?

---

## 📊 Dataset Info

- 📂 Source: [Pima Indians Diabetes Dataset](https://raw.githubusercontent.com/jbrownlee/Datasets/master/pima-indians-diabetes.csv)
- 🔢 Features:
  - Pregnancies
  - Glucose
  - Blood Pressure
  - Skin Thickness
  - Insulin
  - BMI
  - Diabetes Pedigree Function
  - Age
- 🎯 Target: `Outcome` (0 = Non-Diabetic, 1 = Diabetic)

---

## 🔧 Tools Used

- Python
- Pandas & NumPy
- scikit-learn
- Seaborn & Matplotlib

---

## 🚀 Workflow

1. **Load and Explore the Dataset**
2. **Preprocess** the data
3. **Train-Test Split**
4. **Train Logistic Regression Model**
5. **Evaluate** using:
   - Accuracy Score
   - Confusion Matrix
   - Classification Report
6. **Visualize** the confusion matrix
7. **Make predictions** for new patient data

---

## 📈 Confusion Matrix Visualization

![Confusion Matrix](confusion_matrix.png)

---

## 🧪 Sample Prediction Output

```python
new_data = {
  'pregnancy': [5],
  'Glucose': [120],
  'BloodPressure': [70],
  'SkinThickness': [70],
  'Insulin': [80],
  'BMI': [32.0],
  'DiabetesPedegreeFunction': [0.5],
  'ages': [42]
}

# Diabetes-Prediction-Logistic-Regression
Predicting diabetes using Logistic Regression on the Pima Indians dataset with evaluation metrics and new patient prediction.
