# PREDICTIVE-ANALYTICS-FOR-COLLEGE-ADMISSION-USING-MACHINE-LEARNING
Using machine learning, this project predicts a student's chance of admission to a university based on GRE, TOEFL, CGPA, SOP, LOR, and research experience. The best model is selected using GridSearchCV for accurate predictions.

# Dependencies
Please install all the required dependencies
* numpy
* pandas
* matplotlib
* scikit-learn

# Dataset
The dataset `admission_predict.csv` contains 500 records and 9 columns:
* GRE Score
* TOEFL Score
* University Rating
* SOP
* LOR
* CGPA
* Research
* Chance of Admit (Target variable)

# Usage
1. Load the dataset using pandas
2. Perform data preprocessing and visualization
3. Train multiple regression models using GridSearchCV
4. Select the best model (Linear Regression)
5. Make predictions for new student data

# Sample Prediction
Input format: [GRE, TOEFL, University Rating, SOP, LOR, CGPA, Research]

Example 1: Chance of getting into UCLA = 92.85%
Example 2: Chance of getting into UCLA = 73.62%

# Future Enhancements
* Implement advanced models like XGBoost or Gradient Boosting
* Deploy as a Flask web app for interactive predictions
* Include feature correlation heatmaps and pairplots for better insights

