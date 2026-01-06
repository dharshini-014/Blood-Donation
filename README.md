# Blood-Donation
Objective

To predict whether a donor will donate blood again using past donation history such as donation frequency, total volume donated, and time since first and last donation.

 Dataset Description

The dataset includes the following features:

Months since last donation

Number of donations

Total volume donated (in cc)

Months since first donation

Target variable: Donation in March 2007 (1 = Yes, 0 = No)

 Approach

Performed data preprocessing, including removal of unwanted columns, duplicate records, outlier handling using the IQR method, and feature scaling.

Conducted exploratory data analysis (EDA) to understand feature distributions, correlations, and class imbalance.

Built and evaluated multiple machine learning models such as K-Nearest Neighbors (KNN), Logistic Regression, and Random Forest.

Applied hyperparameter tuning using GridSearchCV to optimize model performance.

Compared models using evaluation metrics like accuracy, precision, recall, F1-score, and ROC-AUC.

 Results

K-Nearest Neighbors (KNN) achieved the best performance after hyperparameter tuning.

Random Forest showed consistent and reliable results, making it a strong alternative for deployment.

Proper preprocessing and feature scaling significantly improved model accuracy.
