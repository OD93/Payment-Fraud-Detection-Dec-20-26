## Project Workflow – Notebook-by-Notebook Explanation

The project follows a structured machine learning workflow, covering data ingestion, exploratory analysis, preprocessing, supervised learning, class imbalance handling, model optimization, anomaly detection and model explainability.

### Notebook 01 – Data Ingestion and Conversion
- Loaded the original transaction dataset.
- Inspected the dataset structure, dimensions and data types.
- Removed sensitive authentication fields from the modelling dataset.
- Converted the source data into CSV format for further analysis.

**Objective:** Prepare the transaction dataset for analysis and modelling.

### Notebook 02 – Exploratory Data Analysis
- Examined dataset dimensions, data types and missing values.
- Analysed the distribution of legitimate and fraudulent transactions.
- Explored numerical and categorical variables.
- Investigated transaction patterns and relationships between variables.
- Identified potential data quality issues and patterns relevant to fraud detection.

**Objective:** Understand the dataset, identify important patterns and assess the fraud distribution.

### Notebook 03 – Data Quality and Validation
- Examined missing values, duplicate records and inconsistent data.
- Investigated unusual values and categorical distributions.
- Reviewed potential data leakage and identifier-related concerns.
- Analysed important transaction and account characteristics.
- Validated the dataset before model preparation.

**Objective:** Ensure the data is suitable and reliable for machine learning.

### Notebook 04 – Data Preparation and Feature Engineering
- Prepared the existing numerical and categorical features.
- Applied preprocessing techniques for missing values and categorical variables.
- Used numerical scaling and categorical encoding.
- Created a preprocessing pipeline using Scikit-learn.
- Split the data into training and validation datasets.
- Saved the processed datasets, feature names and preprocessing pipeline.

**Objective:** Convert the raw transaction data into a model-ready format while retaining the existing feature set.

### Notebook 05 – Baseline Fraud Detection Models
Developed and evaluated six baseline machine learning algorithms:

1. Logistic Regression
2. Decision Tree
3. Random Forest
4. XGBoost
5. Linear SVM
6. RBF SVM

- Trained the models using the prepared training dataset.
- Generated predictions on the validation dataset.
- Compared Accuracy, Precision, Recall, F1-Score, ROC-AUC and PR-AUC.
- Established baseline performance for subsequent optimization.

**Objective:** Establish baseline performance and identify promising algorithms for fraud detection.

### Notebook 06 – Class Imbalance and Balancing
- Addressed the highly imbalanced target variable, where fraudulent transactions represented approximately 1.58% of the dataset.
- Applied class weighting to supported Scikit-learn algorithms.
- Used `scale_pos_weight` for XGBoost.
- Evaluated balanced versions of the six algorithms.
- Compared balanced model performance against baseline results.

**Objective:** Improve the models' ability to identify minority-class fraudulent transactions.

### Notebook 07 – Hyperparameter Tuning and Model Optimization
- Applied GridSearchCV to optimize the six machine learning algorithms.
- Used Stratified K-Fold cross-validation with three folds.
- Optimized model parameters using Average Precision (PR-AUC) as the scoring metric.
- Retained class imbalance handling during model tuning.
- Evaluated the tuned models on the validation dataset.
- Compared baseline, balanced and tuned model performance.

**Objective:** Identify better model configurations and improve fraud detection performance.

### Notebook 08 – Decision Threshold Optimization
- Focused on the tuned XGBoost and Random Forest models.
- Generated Out-of-Fold (OOF) predictions using cross-validation.
- Evaluated different decision thresholds.
- Selected thresholds based on the F1-Score.
- Applied the selected thresholds to validation predictions.
- Compared precision, recall, F1-Score and false-positive counts.

**Objective:** Optimize the classification threshold to achieve a more suitable precision-recall trade-off.

### Notebook 09 – Anomaly Detection
Explored two unsupervised anomaly detection algorithms:

1. Isolation Forest
2. Local Outlier Factor (LOF)

- Trained the algorithms on sampled transaction datasets.
- Generated anomaly predictions.
- Evaluated their ability to identify fraudulent transactions.
- Compared their performance on a common validation sample.

**Objective:** Investigate whether unsupervised anomaly detection can identify fraudulent transactions without relying on labelled fraud examples during model training.

### Notebook 10 – Final Model Evaluation and SHAP Explainability
- Compared the tuned XGBoost and Random Forest models at their selected decision thresholds.
- Analysed confusion matrices and classification metrics.
- Selected Tuned XGBoost as the preferred model candidate.
- Examined built-in XGBoost feature importance.
- Applied SHAP to understand global feature contributions.
- Generated SHAP summary, bar and waterfall plots.
- Examined individual True Positive, False Positive and False Negative predictions.
- Compared built-in feature importance with mean absolute SHAP values.
- Saved the final model and evaluation reports.

**Objective:** Consolidate model evaluation, select a preferred candidate and explain the factors influencing model predictions.

### Notebook 11 – Model Validation and Performance Monitoring
*Planned extension*

This notebook is intended to cover:
- Further model validation.
- Prediction and data distribution monitoring.
- Population Stability Index (PSI).
- Performance monitoring over time.
- Identification of potential data and model drift.

**Objective:** Explore how model performance and data stability can be monitored after model development.

---

## Overall Project Outcome

The project demonstrates an end-to-end machine learning workflow for credit card fraud detection, from raw transaction data preparation to model development, optimization and explainability.

**Preferred Model Candidate:** Tuned XGBoost

**Selected Decision Threshold:** 0.7716

**Validation Performance:**

| Metric | Result |
|---|---:|
| Accuracy | 95.05% |
| Precision | 7.40% |
| Recall | 20.52% |
| F1-Score | 0.1088 |
| ROC-AUC | 0.7715 |
| PR-AUC | 0.0520 |

**Key Technologies:** Python, Pandas, NumPy, Scikit-learn, XGBoost, Matplotlib, SHAP and Joblib.

**Note:** The reported results are from a validation dataset used during model development and comparison. They should not be interpreted as independent test-set or production performance. Notebook 11 is a planned extension, not a completed part of the current workflow.

**Note on Project Files:** Some large files, including the original dataset, processed datasets, intermediate model files and serialized artifacts, have been excluded from this repository due to GitHub file-size limitations. The notebooks, methodology, evaluation reports and selected visualizations are provided to demonstrate the complete machine learning workflow. These files can be reproduced by running the notebooks in sequence using the original dataset.
