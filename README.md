Disease Prediction Using Machine Learning

Overview

This project predicts diseases from patient symptoms using four supervised machine learning classifiers: Random Forest, Support Vector Machine (SVM), Decision Tree and XGBoost. It is intended for learning and research, not for medical diagnosis.

Dataset

The Disease Prediction Using Machine Learning dataset was obtained from Kaggle under the DbCL-1.0 license. It contains a training file and a testing file, of which only the training file is used in this project. The training data originally had 4,920 records, reduced to 304 after removing exact duplicates. It includes 132 symptom features and one target variable, prognosis, covering 41 disease classes.

Methodology

The dataset was downloaded through the Kaggle API, extracted, inspected and cleaned. The features and target were then separated and divided into 243 training and 61 testing records using a stratified 80:20 split with a random state of 42. The split was checked for matching features, missing values and overlapping records. Four baseline models were trained and evaluated, followed by hyperparameter tuning with grid search. Random Forest and SVM were tuned using 4-fold stratified cross-validation, while Decision Tree and XGBoost used 5-fold stratified cross-validation. The models were evaluated using accuracy, precision, recall, F1-score and confusion matrices. Symptom frequencies and symptom-disease correlations were also visualized.

Results

Random Forest achieved 100% test accuracy both before and after tuning. SVM also achieved 100% in both cases. Decision Tree recorded 70.49% test accuracy before and after tuning, with a mean cross-validation accuracy of 62.19%. XGBoost recorded 88.52% test accuracy with default settings and 85.25% after tuning, with a mean cross-validation accuracy of 87.23%.

Tools and Libraries

Python, Google Colab, Kaggle API, Pandas, NumPy, Scikit-learn, XGBoost, Matplotlib and Seaborn.

How to Run

Open the notebook in Google Colab, add your Kaggle username and key to Colab Secrets, install or upgrade the Kaggle package, and then run the remaining cells in order, starting with the dataset download.

Limitations

The test set contains only 61 records. The perfect scores apply to this dataset and split and do not demonstrate real-world diagnostic reliability. The separate testing file has not been used for evaluation.

Author

Soupayan Dhar [St. Xavier's college, Kolkata (Autonomous)]
