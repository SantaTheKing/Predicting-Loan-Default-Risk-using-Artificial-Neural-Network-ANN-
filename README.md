# LendingClub Loan Default Prediction

A machine learning project to predict loan defaults using LendingClub's peer-to-peer lending data.

## 📈 Dashboard
See the Dashboard: [LendindClub DashBoard](https://app.powerbi.com/view?r=eyJrIjoiZTRkNjQ5ODUtMDJhMC00ZWVkLWFiMmMtMDg1YWE0ZGQwNGM1IiwidCI6IjYxMmVmMjI1LTZmZTgtNGM3Mi1hNjg5LTdlYWM5OTk2ODJlZCIsImMiOjR9)

## 📊 Dataset

The dataset is available on Kaggle: [LendingClub Loan Data](https://www.kaggle.com/datasets/alejandrosantaacosta/lendingclubloan)

## 🏢 Business Context

LendingClub is a US peer-to-peer lending company headquartered in San Francisco, California. It was the first peer-to-peer lender to register its offerings as securities with the Securities and Exchange Commission (SEC) and to offer loan trading on a secondary market. LendingClub is the world's largest peer-to-peer lending platform.

### Business Problem

When LendingClub receives a loan application, the company must make a decision for loan approval based on the applicant's profile. Two types of risks are associated with this decision:

1. **False Negative Risk**: If the applicant is likely to repay the loan, then not approving the loan results in a loss of business
2. **False Positive Risk**: If the applicant is not likely to repay the loan (likely to default), then approving the loan may lead to financial loss

## 🎯 Project Objective

Develop machine learning models to predict loan defaults and help LendingClub make informed lending decisions while minimizing financial risks.

## 📁 Project Structure

```
LendingClub/
├── README.md                           # Project documentation
├── LoanDefaultersPrediction.ipynb      # Main Jupyter notebook
├── Datadict.md                         # Data dictionary
├── Description.md                      # Project description
└── .gitignore                          # Git ignore file
```

## 🔧 Installation & Requirements

Install the required packages:

```bash
pip install pandas numpy seaborn scipy matplotlib hvplot
pip install scikit-learn xgboost tensorflow
```

### Dependencies

- **Data Analysis**: pandas, numpy, seaborn, matplotlib, hvplot
- **Statistical Analysis**: scipy
- **Machine Learning**: scikit-learn, xgboost
- **Deep Learning**: tensorflow, keras
- **Visualization**: matplotlib, seaborn, hvplot

## 📋 Project Workflow

### 1. Data Import and Setup
- Install required packages (seaborn, hvplot, tensorflow)
- Import necessary libraries and dependencies
- Load the LendingClub dataset

### 2. Preliminary Data Analysis
- Load data with automatic delimiter detection
- Display basic dataset information and statistics
- Initial data exploration

### 3. Exploratory Data Analysis (EDA)
Comprehensive analysis of key variables:
- **loan_status**: Target variable analysis
- **Correlation Analysis**: Heat map to identify feature correlations
- **installments**: Relationship with loan status
- **grade & sub_grade**: Credit grade analysis
- **home_ownership**: Housing status impact
- **int_rate & annual_inc**: Interest rate and income analysis
- **emp_title & emp_length**: Employment factors
- **issue_d, earliest_cr_line**: Date-related features
- **pub_rec, initial_list_status, application_type, mort_acc, pub_rec_bankruptcies**: Additional risk factors

### 4. Data Preprocessing
- **Data Structure Analysis**: Shape and missing values assessment
- **Missing Values**: Calculate percentages and handle missing data
- **Categorical Variables**: Create dummy variables
- **Feature Engineering**: Process address data

### 5. Train-Test Split
- Calculate class weights for imbalanced dataset
- Split data into training (67%) and testing (33%) sets
- Random state = 42 for reproducibility

### 6. Outlier Removal
Remove extreme outliers from training data:
- annual_inc ≤ 250,000
- dti ≤ 50
- open_acc ≤ 40
- total_acc ≤ 80
- revol_util ≤ 120
- revol_bal ≤ 250,000

### 7. Data Normalization
- Separate features (X) and target (y)
- Apply MinMaxScaler for feature scaling
- Normalize both training and testing sets

### 8. Model Building

#### XGBoost Classifier
- Implement XGBoost with label encoder disabled
- Train and evaluate model performance

#### Artificial Neural Networks (ANNs)
- **Custom evaluation function**: Comprehensive model assessment
- **Learning curve visualization**: Monitor training progress
- **Neural network architecture**:
  - Input layer with batch normalization
  - 3 hidden layers (150 neurons each) with ReLU activation
  - Dropout layers for regularization
  - Output layer with sigmoid activation
- **Training configuration**:
  - Adam optimizer with learning rate 0.001
  - Binary crossentropy loss
  - AUC metric monitoring
  - 20 epochs with batch size 32

#### Random Forest Classifier
- Implement Random Forest with 100 estimators
- Option for hyperparameter tuning with RandomizedSearchCV
- Model training and evaluation

## 📊 Model Evaluation

Each model is evaluated using:
- **Accuracy Score**: Overall prediction accuracy
- **Classification Report**: Precision, recall, F1-score by class
- **Confusion Matrix**: True/false positives and negatives
- **ROC-AUC Score**: Area under the ROC curve
- **Learning Curves**: Training progress visualization (for ANN)

## 🚀 Usage

1. Clone the repository
2. Install required dependencies
3. Download the dataset from Kaggle
4. Open `LoanDefaultersPrediction.ipynb` in Jupyter Notebook
5. Update the data path in the notebook
6. Run all cells to execute the complete pipeline

## 📈 Results

The project implements three different machine learning approaches:
| Model          | Score | Interpretation                                                                                                  |
|----------------|-------|----------------------------------------------------------------------------------------------------------------|
| Random Forest  | 0.724 | Just above 0.7, which is generally considered an acceptable but not excellent model. Although it distinguishes between classes, there is still considerable confusion (false positives and false negatives weigh in). |
| XGBoost        | 0.734 | Slightly better than Random Forest, but the difference is not large. This value indicates moderate discrimination power, better than random guessing but still far from optimal. |
| ANNs (Neural Networks) | 0.906 | A value above 0.9 is considered very good → the model correctly distinguishes between clients with and without the event (e.g., default, mortgage, etc.). The neural network is learning more complex patterns than the other two models. |

Each model provides insights into loan default prediction with comprehensive evaluation metrics.

