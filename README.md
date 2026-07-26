# 🎓 College Student Placement Prediction

A comprehensive end-to-end Machine Learning project predicting campus placement outcomes based on academic, extracurricular, and skill-based features using a benchmark of 11 classification algorithms.

---

## 📌 Project Overview

Campus placement is a critical metric for higher education success. This project investigates whether a student's placement status (`Placed` vs. `Not Placed`) can be accurately predicted using measurable indicators such as **CGPA, IQ, Internship Experience, Communication Skills, and Academic Performance**.

The workflow includes Data Cleaning, Exploratory Data Analysis (EDA), Feature Engineering, Model Training, Cross-Validation, and Model Evaluation using various metrics (Accuracy, Precision, Recall, F1-Score, ROC-AUC).

---

## 📊 Dataset & Features

* **Dataset Size:** 10,000 student records
* **Target Variable:** `Placement_Status` (`1` = Placed, `0` = Not Placed)

### Key Features:
| Feature Category | Features Included |
| :--- | :--- |
| **Academic Performance** | `CGPA`, `IQ`, `Prev_Sem_Result`, `Academic_Performance` |
| **Practical Experience** | `Internship_Experience`, `Projects_Completed` |
| **Soft Skills & Extracurriculars** | `Communication_Skills`, `Extra_Curricular_Score` |

---

## 🛠️ Tech Stack & Libraries

* **Language:** Python 3.x
* **Data Processing & Analysis:** `Pandas`, `NumPy`
* **Visualization:** `Matplotlib`, `Seaborn`
* **Machine Learning Framework:** `Scikit-Learn`
* **Workflow & Pipeline:** Jupyter Notebook / Kaggle / Google Colab

---

## ⚙️ Project Pipeline

1. **Exploratory Data Analysis (EDA):** Analyzing feature distributions, correlations, and target balance.
2. **Data Preprocessing & Feature Engineering:**
   * Handled categorical encodings and scaled numerical features where appropriate.
   * Addressed target-derived features to prevent **Data Leakage**.
3. **Model Training & Evaluation:**
   * Split data into Training and Testing sets (`80/20`).
   * Evaluated **11 Machine Learning Algorithms** using 5-Fold Cross-Validation.

---

## 🤖 Models Compared

1. Logistic Regression
2. Random Forest Classifier
3. Decision Tree Classifier
4. Gradient Boosting Classifier
5. Support Vector Machine (SVM)
6. K-Nearest Neighbors (KNN)
7. Naive Bayes (GaussianNB)
8. AdaBoost Classifier
9. Extra Trees Classifier
10. Bagging Classifier
11. Linear Discriminant Analysis (LDA)

---

## 💡 Important Note on Synthetic Data & Perfect Metrics

> **Note for Reviewers & Presenters:** > Tree-based models (such as Random Forest, Decision Tree, and Gradient Boosting) achieve **100% accuracy** on this dataset. This occurs because the underlying dataset is **synthetically generated with perfectly separable, rule-based logic**. In a real-world scenario, human placement data contains natural noise and overlaps. The exact separability here demonstrates the capability of decision trees to capture perfect rule bounds without implying overfitting.

---

