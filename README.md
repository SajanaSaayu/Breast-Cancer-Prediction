# Breast-Cancer-Prediction

This project focuses on building and comparing different Machine Learning classification models using the Breast Cancer Wisconsin Dataset available in the Scikit-learn library.

The main objective is to classify breast cancer tumours into two categories:

Malignant (0): Cancerous tumour.

Benign (1): Non-cancerous tumour.

Five different classification algorithms are implemented to predict the diagnosis and compare their performance using various evaluation metrics.

Dataset Information

Dataset Name: Breast Cancer Wisconsin Dataset

Source: Scikit-learn

Total Records: 569

Total Features: 30

Target Variable: Diagnosis

Classification Type: Binary Classification

The dataset contains numerical features describing characteristics of cell nuclei, such as radius, texture, perimeter, area, smoothness and compactness.

Technologies and Libraries Used

Python

Jupyter Notebook

Pandas

NumPy

Matplotlib

Seaborn

Scikit-learn

Project Workflow

1. Data Loading

Loaded the Breast Cancer Wisconsin dataset using load_breast_cancer() from Scikit-learn.

Converted the dataset into a Pandas DataFrame.

2. Data Inspection

Checked dataset shape and structure.

Examined data types.

Generated statistical summaries using describe().

3. Data Preprocessing

Checked for missing values using isnull().sum().

No missing values were found in the dataset.

Separated independent variables (features) and dependent variable (target).

Split the dataset into 80% training data and 20% testing data.

Applied StandardScaler for feature scaling.

4. Classification Algorithms

Implemented the following five classification algorithms:

Logistic Regression

Decision Tree Classifier

Random Forest Classifier

Support Vector Machine (SVM)

K-Nearest Neighbors (KNN)

5. Model Evaluation and Comparison

Evaluated the classification models using the following metrics:

Accuracy

Precision

Recall

F1-score

Malignant Recall

The performance of all five algorithms was compared to identify the best and worst-performing models.


| Classification Algorithm | Accuracy | Precision | Recall | F1 Score |
|--------------------------|----------|-----------|--------|----------|
| Logistic Regression      | 98.25%   | 98.61%    | 98.61% | 98.61%   |
| Decision Tree            | 92.11%   | 95.65%    | 91.67% | 93.62%   |
| Random Forest            | 95.61%   | 95.89%    | 97.22% | 96.55%   |
| SVM                      | 97.37%   | 98.59%    | 97.22% | 97.90%   |
| KNN                      | 95.61%   | 95.89%    | 97.22% | 96.55%   |




Based on the malignant recall evaluation:

| Classification Algorithm | Malignant Recall |
|--------------------------|-----------------|
| Logistic Regression      | 97.62%          |
| Decision Tree            | 92.86%          |
| Random Forest            | 92.86%          |
| SVM                      | 97.62%          |
| KNN                      | 92.86%          |


Key Observations:

Logistic Regression and SVM achieved the highest malignant recall of 97.62%.

Decision Tree, Random Forest and KNN achieved a malignant recall of 92.86%.

Logistic Regression and SVM demonstrated better performance in identifying malignant cases based on recall.

Conclusion

This project demonstrates the implementation of five Machine Learning classification algorithms using the Breast Cancer Wisconsin dataset.

The models were trained and evaluated using different performance metrics. Based on malignant recall, Logistic Regression and SVM performed better than the other three algorithms.

This project helped in understanding data preprocessing, feature scaling, classification algorithms and model evaluation techniques.

