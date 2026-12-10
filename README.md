 Titanic Survival Prediction Using Machine Learning

Project Overview
This project predicts whether a Titanic passenger survived or not using machine learning classification algorithms.

 Objective
To predict passenger survival based on passenger information and demonstrate feature engineering, missing value handling, model training and explainability.

 Dataset
Titanic Survival Dataset

Dataset link:
https://www.kaggle.com/datasets/bhanupratapbiswas/titanic-survival-datasets

 Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

 Feature Engineering
- Extracted passenger titles from names.
- Created family size.
- Created cabin presence feature.

 Data Preprocessing
- Missing age values filled using median.
- Missing fare values filled using median.
- Missing embarked values filled using mode.
- Categorical variables encoded using One-Hot Encoding.
- Numerical features standardized.

 Machine Learning Models
1. Logistic Regression
2. Random Forest Classifier
3. Gradient Boosting Classifier

 Model Evaluation
- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC
- Confusion Matrix

 Explainability
Random Forest Feature Importance is used to identify important passenger features.

 Inference Example
The saved model predicts whether a new passenger is likely to survive.

 Project Files
- Titanic_Survival_Prediction.ipynb
- titanic_survival_model.pkl
- titanic_processed.csv
- README.md

 How to Run
1. Open the notebook in Google Colab.
2. Upload titanic.csv.
3. Execute all cells.
4. Train and evaluate the classification models.
5. Download the saved model.
6. Test a new passenger using the inference example.

## Conclusion
The project demonstrates how machine learning can be used to predict Titanic passenger survival through feature engineering, preprocessing, classification and model explainability.
