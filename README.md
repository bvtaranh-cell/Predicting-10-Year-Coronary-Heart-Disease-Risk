# Predicting 10-Year Coronary Heart Disease (CHD) Risk

**Course:** SAT 5141 – Clinical Decision Support and Modeling  
**Project Group:** 3  
**Project Members:** Blessing V. Taranhike and Leona R. Chazanga

## 1. Project Overview

This project develops machine learning models to predict the risk of developing coronary heart disease (CHD) within ten years using patient health and lifestyle information from a Framingham Heart Study-derived dataset.

The aim is to explore how routinely collected health information can support early identification of individuals who may be at increased risk of CHD.

## 2. Aim and Objectives

The main aim is to build and evaluate models that predict ten-year CHD risk.

The objectives are to:
- Explore and prepare the Framingham dataset.
- Identify relevant health and lifestyle risk factors.
- Train and compare different machine learning models.
- Evaluate model performance using appropriate classification metrics.
- Identify the model that performs best based on the selected evaluation metric.

## 3. Dataset Description

The project uses a Framingham Heart Study-derived dataset containing **4,240 patient records and 16 columns**, including 15 predictor variables and one target variable.

The predictors include age, sex, smoking status, cigarettes smoked per day, blood pressure, cholesterol, BMI, diabetes, glucose, and other health indicators.

The target variable is `TenYearCHD`:
- `0` – No CHD event within ten years.
- `1` – CHD event within ten years.

The dataset is imbalanced, with approximately 15.2% positive cases and 84.8% negative cases.

## 4. Methodology

The project followed these main steps:

1. **Data exploration:** Examined the dataset, variable distributions, and missing values.
2. **Data preprocessing:** Used median imputation for numerical variables and most-frequent imputation for categorical variables. Numerical features were standardized, and categorical features were one-hot encoded.
3. **Feature preparation:** Added missingness indicators and engineered a pulse pressure feature calculated as systolic blood pressure minus diastolic blood pressure.
4. **Data splitting:** Used a stratified 70% training, 15% validation, and 15% testing split.
5. **Model development:** Trained and compared four machine learning algorithms.
6. **Hyperparameter tuning:** Applied RandomizedSearchCV with five-fold stratified cross-validation.
7. **Evaluation:** Assessed performance using ROC-AUC, PR-AUC, sensitivity, specificity, precision, F1-score, and other classification metrics.

## 5. Models Used

The following models were developed and compared:

- Logistic Regression
- Decision Tree
- Random Forest
- XGBoost

XGBoost was selected in the final modelling stage because it achieved the highest validation PR-AUC.

## 6. Results

The final selected model was the tuned XGBoost classifier. Its performance on the held-out test set is shown below.

| Metric | Test Result |
|---|---:|
| Accuracy | 62.74% |
| Sensitivity | 62.50% |
| Specificity | 62.78% |
| Precision | 22.99% |
| F1-score | 0.3361 |
| ROC-AUC | 0.6876 |
| PR-AUC | 0.3417 |

A classification threshold of approximately **0.1364** was selected using out-of-fold training predictions, with the aim of achieving at least 70% sensitivity while maximizing precision among eligible thresholds.

The test results show that the model can identify some individuals at risk, but its performance is moderate and it produces a considerable number of false-positive predictions.

## 7. Key Findings

- Age was the most influential feature in the permutation importance analysis.
- Glucose, total cholesterol, sex, cigarettes smoked per day, and BMI were also influential.
- The class imbalance made identifying positive CHD cases challenging.
- The results demonstrate the potential of machine learning for exploring CHD risk, but further improvement and validation are needed.

Feature importance reflects predictive contribution and does not establish causation.

## 8. Tools and Libraries

The project was developed using Python and the following libraries:

- pandas and NumPy
- Matplotlib
- scikit-learn
- XGBoost
- joblib
- Jupyter Notebook

## 9. How to Run the Project

1. Clone or download this repository.
2. Install the required libraries:

   ```bash
   pip install pandas numpy matplotlib scikit-learn xgboost joblib jupyter
   ```

3. Place the dataset file (`framingham.csv`) in the location expected by the notebook.
4. Open the project notebook using Jupyter Notebook or JupyterLab.
5. Run the notebook cells in order.

Check the notebook for the exact dataset path and output locations.

## 10. Limitations

- The dataset contains fewer CHD-positive cases than negative cases.
- The model's precision is relatively low, meaning some individuals identified as high risk may not experience a CHD event within ten years.
- The model has not been externally validated on an independent population.
- The results should not be used as a substitute for professional medical assessment.

## 11. References

- Beunza, J. J., et al. (2019). Comparison of Machine Learning Algorithms for Clinical Event Prediction (Risk of Coronary Heart Disease). *Journal of Biomedical Informatics, 97*, 103257. https://doi.org/10.1016/j.jbi.2019.103257
- Raman, et al. (2026). Machine Learning for Coronary Heart Disease Prediction: Comparative Analysis of Framingham and Cleveland Subset of the UCI Dataset with SHAP-Based Interpretability. *Epidemiologia, 7*(3), 75. https://doi.org/10.3390/epidemiologia7030075

---

**Note:** This project was completed as part of SAT 5141 – Clinical Decision Support and Modeling. The model is intended for academic and research purposes only.
