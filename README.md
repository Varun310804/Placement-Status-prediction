# Placement Status Prediction using Logistic Regression

## Overview
This notebook demonstrates the process of predicting student placement status (Placed/Not Placed) based on various academic and demographic features using a Logistic Regression model.

## Dataset
The dataset used contains information about students' academic performance (SSC, HSC, Degree percentages), specialization, work experience, entrance test scores, MBA scores, and their final placement status and salary.

## Steps Involved

### 1. Data Loading
The dataset `Placement_Data_Full_Class.csv` is loaded into a pandas DataFrame.

### 2. Data Preprocessing
- **Column Dropping**: Irrelevant columns like `salary` (due to NaN for 'Not Placed' students) and `sl_no` (serial number) are removed.
- **Target Encoding**: The `status` column is encoded into numerical values (1 for 'Placed', 0 for 'Not Placed').
- **One-Hot Encoding**: Categorical features such as `gender`, `ssc_b`, `hsc_b`, `hsc_s`, `degree_t`, `workex`, and `specialisation` are converted into numerical format using one-hot encoding.

### 3. Exploratory Data Analysis (EDA)
- **Target Variable Distribution**: Visualizing the distribution of 'Placement Status' to understand the class balance.
- **Numerical Feature Distribution**: Box plots are used to visualize the distribution of numerical features (`ssc_p`, `hsc_p`, `degree_p`, `etest_p`, `mba_p`) against the placement status, helping to identify potential correlations.

### 4. Train-Test Split
The preprocessed data is split into training and testing sets (80% training, 20% testing) to evaluate the model's performance on unseen data. Stratified sampling is used to maintain the proportion of placement status in both sets.

### 5. Model Training
A Logistic Regression model is initialized and trained on the training data. The `liblinear` solver is chosen for its efficiency with smaller datasets and its support for L1 and L2 regularization.

### 6. Model Evaluation
The trained model's performance is evaluated using several metrics on the test set:
- **Confusion Matrix**: Visualizes the counts of true positives, true negatives, false positives, and false negatives.
- **Accuracy**: Overall correctness of the model.
- **Precision**: The proportion of true positive predictions among all positive predictions.
- **Recall**: The proportion of true positive predictions among all actual positives.
- **F1-Score**: The harmonic mean of precision and recall.
- **Classification Report**: Provides a comprehensive summary of precision, recall, and F1-score for each class.

## Results

(The results will be displayed after running the evaluation cells)
