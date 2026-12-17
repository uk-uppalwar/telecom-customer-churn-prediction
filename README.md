# telecom-customer-churn-prediction
Predicting telecom customer churn using a Random Forest Classifier in Python, with data cleaning, label encoding, and hyperparameter tuning using GridSearchCV (accuracy improved from 79.5% to 81.3%).

# Random Forest Classifier: Telecom Customer Churn Prediction

Customer churn is a big problem for telecom companies, because keeping an existing customer is often cheaper than finding a new one. This project builds a **Random Forest Classifier** that predicts whether a customer is likely to churn, based on their demographic, service, contract and billing details.

## Project Files

- `random_forest_churn.ipynb` : the full notebook with code, graphs and results
- `customer_churn.csv` : the dataset (7,043 customers, 21 columns)

## Steps Followed

1. Loaded the dataset and checked its structure
2. Checked null values and duplicate rows
3. Fixed the `TotalCharges` column (it contained blank text values). Converted it to numbers and filled the blanks using MonthlyCharges × tenure
4. Checked outliers with box plots and plotted the churn distribution
5. Dropped the `customerID` column
6. Converted text columns to numbers using Label Encoding
7. Split the data into 80% training and 20% testing
8. Trained a Random Forest Classifier
9. Tuned the model using GridSearchCV (2-fold cross-validation)
10. Compared the model before and after tuning

## Results

| Model | Accuracy |
|---|---|
| Random Forest (default) | 79.5% |
| Random Forest (tuned) | 81.3% |

**Best parameters found:** `criterion='entropy'`, `max_depth=10`, `min_samples_leaf=3`, `min_samples_split=2`, `n_estimators=300`

**Note:** the data is imbalanced, with far more customers who stayed than customers who churned. The default model found only 47% of the customers who actually churned (recall), so accuracy alone doesn't tell the full story.

## Tools Used

Python, Pandas, Matplotlib, Seaborn, Scikit-learn

## How to Run

1. Download or clone this repository
2. Install the libraries: `pip install pandas matplotlib seaborn scikit-learn`
3. Open the notebook in Jupyter Notebook or Google Colab
4. Keep `customer_churn.csv` in the same folder as the notebook, then run all cells

Note: GridSearchCV tries many combinations, so the tuning step can take a few minutes.

## Author

uk-uppalwar
