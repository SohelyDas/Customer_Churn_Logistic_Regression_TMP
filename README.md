# Customer Churn Analysis Using Logistic Regression
**Author:** Sohely Das | The Manhattan Project — Data Science Masterclass | Project 2

## Problem statement
Estimate historical telecom subscriber churn using account, service and billing attributes and support aggregate customer-retention analysis.

## Dataset and method
Merge customer_data.csv, internet_data.csv and churn_data.csv by a verified one-to-one customerID join. The provided data dictionary is included unchanged. Clean hidden missing charges, stratify development/validation/test partitions, preprocess within cross-validation, compare logistic regularization and RFE feature selection, select a cutoff by validation F1, evaluate the independent test set and interpret coefficients.

## Results
| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Baseline 0.50 | 0.7999 | 0.6447 | 0.5481 | 0.5925 | 0.8415 |
| Optimized 0.50 | 0.7984 | 0.6406 | 0.5481 | 0.5908 | 0.8413 |
| Optimized selected threshold | 0.7708 | 0.5537 | 0.7032 | 0.6196 | 0.8413 |

## Key findings
- Merged subscribers: 7,043; cleaned records: 7,043; observed churn: 26.54%.
- Development/validation/test records: 4,225/1,409/1,409.
- Model CV ROC-AUC: 0.8484.
- Encoded features: 28; selected: 28.
- Validation F1-optimized cutoff: 0.36; Youden J alternative: 0.26.
- Test accuracy: 77.08%; precision: 55.37%; recall: 70.32%; F1: 0.6196.
- Test ROC-AUC: 0.8413; Average Precision: 0.6290.
- Development contract churn rates: Two year: 2.5%; One year: 10.8%; Month-to-month: 43.1%.
- Largest positive coefficients: cat__InternetService_Fiber optic, num__TotalCharges, cat__StreamingTV_Yes, cat__StreamingMovies_Yes.
- Largest negative coefficients: cat__Contract_Two year, num__tenure, num__MonthlyCharges, cat__Contract_One year.


## Recommendations and limitations
Improve onboarding, support, contract choice and billing clarity. Validate retention outreach costs and fairness, monitor model drift and avoid punitive or discriminatory individual decisions. Coefficients are associations, not causal proof; the compact search and historical data limit generalizability.

## Reproduce
Open Customer_Churn_Logistic_Regression.ipynb in Google Colab, upload the three original CSVs, and run all cells. The optional Telecom_Churn_Data_Dictionary.csv documents the variables. README and result tables are created automatically.

## Author
Sohely Das, B.Tech CSE, Government College of Engineering and Ceramic Technology, Kolkata.
GitHub: https://github.com/SohelyDas
