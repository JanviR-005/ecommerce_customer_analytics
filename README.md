# E Commerce Customer Analytics and Segmentation

## Project Overview

This project analyzes 541,909 transactions from an online retailer spanning December 2010 to December 2011. The analysis includes RFM segmentation, cohort retention analysis, churn prediction, and market basket analysis.

Key deliverables include three interactive Tableau dashboards and machine learning models achieving 75% churn prediction accuracy with 0.82 ROC AUC and 0.74 R² in revenue forecasting.

## Data

**Source:** UCI Machine Learning Repository - Online Retail Dataset  
**Link:** http://archive.ics.uci.edu/ml/datasets/Online+Retail

**Dataset Characteristics:**

- 541,909 transactions (392,692 after cleaning)
- December 2010 to December 2011
- 4,372 unique customers
- 4,070 unique products
- 38 countries

**Attributes:**

- InvoiceNo, StockCode, Description, Quantity
- InvoiceDate, UnitPrice, CustomerID, Country

**Data Files:**

- data/Online Retail.xlsx
- data/cleaned_retail_data.csv
- data/cohort_retention_analysis.csv
- data/market_basket_rules_clean.csv

## Project Structure

```
ecommerce_customer_analytics/
├── data/
│   ├── Online Retail.xlsx
│   ├── cleaned_retail_data.csv
│   ├── cohort_retention_analysis.csv
│   └── market_basket_rules_clean.csv
├── notebooks/
│   └── retail_analytics_complete.ipynb
├── tableau/
│   ├── Retail_Analytics_Dashboard.twbx
│   └── dashboard_screenshots/
│       ├── dashboard_1_executive.png
│       ├── dashboard_2_rfm_segmentation.png
│       └── dashboard_3_products_retention.png
├── outputs/
│   ├── churn_predictions.csv
│   ├── ml_models_summary.txt
│   ├── xgboost_feature_importance.csv
│   └── eda_visualizations/
├── requirements.txt
└── README.md
```

## Getting Started

### Installation

```bash
# Clone repository
git clone https://github.com/JanviR-005/ecommerce_customer_analytics.git
cd ecommerce_customer_analytics

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

### Running the Analysis

Open and execute the Jupyter notebook:

```bash
jupyter notebook notebooks/retail_analytics_complete.ipynb
```

Runtime: 5 to 8 minutes

View Tableau dashboards:

```bash
# Open with Tableau Public
tableau/Retail_Analytics_Dashboard.twbx
```

## Requirements

```
pandas==2.2.2
numpy==1.26.4
matplotlib==3.9.2
seaborn==0.13.0
scikit-learn==1.3.2
xgboost==2.0.3
mlxtend==0.23.4
scipy==1.16.0
statsmodels==0.14.0
openpyxl==3.1.2
```

**Prerequisites:**

- Python 3.8+
- Jupyter Notebook
- Tableau Public

**Note on Data Files:**
The cleaned_retail_data.zip file contains the cleaned_retail_data.csv file . The file had to be zipped due to size restrictions.
