CAPSTONE PROJECT - 3 
Credit Card Payment Prediction – Classification Modeling 
Problem Statement: 
§ A financial company wants to reduce financial losses by identifying customers who 
are likely to miss their next credit card payment. 
§ Currently, the bank approves credit limits and continues services without accurately 
predicting payment risk. 
Role: 
§ As a Data Scientist your role is to Build and compare multiple classification models to 
predict whether a customer will pay the next month’s bill on time or fail to pay properly. 
About Dataset: 
§ Download Dataset - https://docs.google.com/spreadsheets/d/1C
FazyKy00zHCZTFtyUY47qRbq0pam_A/edit?usp=sharing&ouid=111694247319027905745&rtpof=true&sd=true  
Category
No. of 
Features
Features Included
Description
Encoding / Notation
Customer Profile
5
LIMIT_BAL, GENDER, EDUCATION, MARRIAGE, AGEDemographic and credit-related details of the 
customer
Past Payment Behavior
Bill History
Payment History
Target Variable
6
6
6
PAY_0, PAY_2, PAY_3, PAY_4, PAY_5, PAY_6
BILL_AMT1 – BILL_AMT6
Repayment status over previous 6 months
LIMIT_BAL = Amount in Dollars 
GENDER: 1 = Male, 2 = Female
EDUCATION: 1 = Graduate, 2 = University, 3 = High School, 4 = Others
MARRIAGE: 1 = Married, 2 = Single, 3 = Others
AGE = Years-1 = Paid Duly
1 = 1 Month Delay
2 = 2 Months Delay…
9 = 9+ Months Delay
Monthly credit card bill amounts (last 6 months) Amount in Dollars
PAY_AMT1 – PAY_AMT6
1
Project Objective: 
default payment next month
Monthly payment amounts made (last 6 months) Amount in Dollars
Indicates whether the customer will miss the 
next month payment
1. Build multiple classification models 
2. Compare their performance 
3. Identify the best performing model 
4. Provide business justification 
5. Extract meaningful financial insights 
Business Context (Risks): 
1 = Likely to Miss Payment (High Risk)
0 = Likely to Pay on Time (Low Risk)
• False Negative (Predict 0 (Low Risk) but customer miss payment) à Financial Loss 
• False Positive (Predict 1 (High Risk) but customer is paid on time) à Customer 
dissatisfaction 
TASKS TO COMPLETE 
TASK 1: Business Understanding 
1. Clearly define the problem statement. 
2. Identify: 
a. Which is more costly? False Positive or False Negative? 
3. Choose the most appropriate evaluation metric and justify your choice. 
TASK 2: Data Understanding & EDA 
1. Dataset shape, data types 
2. Check missing values 
3. Class distribution (Target Variable) (Is it imbalanced?) 
4. Visual analysis: 
a. default payment next month rate by gender 
b. default payment next month by education 
c. Age distribution 
d. Payment delay distribution 
5. Correlation analysis 
TASK 3: Data Preprocessing 
1. Handle invalid or unusual values (if any) 
2. Encoding (if needed) 
3. Apply scaling where necessary 
4. Train-test split 
TASK 4: Models Building 
1. Build the following models using default parameters: 
a. Logistic Regression 
b. KNN 
c. SVM 
d. Decision Tree 
e. Random Forest 
f. AdaBoost 
g. XGBoost 
h. LightGBM 
i. CatBoost 
2. Evaluate each using: 
a. Accuracy 
b. Precision 
c. Recall 
d. F1 Score 
TASK 5: Hyperparameter Tuning 
1. Tune at least 3 models by using GridSearchCV or RandomizedSearchCV 
a. SVM 
b. Random Forest 
c. XGBoost 
2. Compare these three models Before tuning vs After tuning 
TASK 6: Model Comparison & Selection 
1. Create the following comparison table for all 9 Models: 
Model Accuracy Precision 
Recall 
F1 
2. Provide the following Insights: 
d. Which model performs best? 
e. Is there any overfitting or underfitting? (plot graphs for the final model) 
f. Which metric influenced your final decision? 
g. Analyze: - 
Does payment delay history influence risk more? - 
Does credit limit affect payment behavior?
