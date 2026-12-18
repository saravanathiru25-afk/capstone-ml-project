# Water Quality Analysis and Pollution Prediction Using Engineered Features

## 1. Abstract
This study presents a machine learning pipeline for water quality pollution classification using engineered domain features (`pH_Deviation`, `Turbidity_Solids_Ratio`, and `Oxygen_Temp_Index`). Decision Tree, Random Forest, and RBF-SVM models are evaluated on a 1,000-sample dataset with a stratified 80/20 split. Random Forest achieves the strongest overall performance (`Accuracy = 0.870`, `ROC-AUC = 0.9303`).

## 2. Introduction and Problem Statement
Timely detection of unsafe water is essential for public health and environmental protection. Fixed single-parameter thresholds often miss combined chemical and thermal stress, motivating multi-feature supervised classification.

## 3. Literature Review
Tree ensembles and kernelized margin classifiers remain standard baselines for tabular environmental monitoring. Incorporating domain-specific ratios alongside raw measurements improves class separability and interpretability.

## 4. Methodology
The dataset is split using stratified sampling (80% train, 20% test). Preprocessing for SVM uses a `StandardScaler` inside a `Pipeline` to prevent feature-scale leakage. Models are compared using Accuracy, Precision, Recall, F1-Score, ROC-AUC, and Confusion Matrix analysis.

## 5. Data Description
The dataset contains 1,000 records with six base attributes (`pH`, `Temperature_C`, `Turbidity_NTU`, `Solids_ppm`, `Conductivity_uS`, `Dissolved_Oxygen`), three engineered features (`pH_Deviation`, `Turbidity_Solids_Ratio`, `Oxygen_Temp_Index`), and a binary `Polluted` target.

## 6. Model Development
Three classifiers were trained and benchmarked:
- Decision Tree (`max_depth=6`)
- Random Forest (`n_estimators=150`)
- Support Vector Machine (`kernel="rbf"`, `C=1.0`, probability estimates enabled)

## 7. Results and Discussion
Random Forest outperformed the other models on accuracy (`0.870`) and ROC-AUC (`0.9303`), compared to Decision Tree (`0.865` accuracy) and RBF-SVM (`0.835` accuracy, `0.8900` ROC-AUC). Confusion matrix analysis on the test set shows 139 true negatives, 11 false positives, 15 false negatives, and 35 true positives, indicating that false-negative reduction remains a priority.

## 8. Conclusion and Future Work
Domain feature engineering paired with Random Forest provides a reliable baseline for pollution screening. Future work should validate on real-world monitoring datasets, optimize decision thresholds for higher recall, and add model explainability (e.g., SHAP).
