# ecommerce-customer-analytics-segmentation
An end-to-end E-Commerce Data Analytics project using Python to explore retail transactions, analyse customer purchasing behaviour, perform RFM customer segmentation, identify product performance, and study customer retention through cohort analysis.
# E-Commerce Customer Analytics & Segmentation

## Project Overview

This project analyses an online retail transactional dataset to understand customer purchasing behaviour, sales performance, product associations, and customer retention.

Using Python, Pandas, NumPy, and data analysis techniques, the project explores transaction data and applies RFM (Recency, Frequency, Monetary) analysis to segment customers based on their purchasing behaviour.

## Project Objectives

* Understand overall sales performance and customer behaviour.
* Clean and prepare retail transaction data.
* Explore sales trends and purchasing patterns.
* Segment customers using RFM analysis.
* Analyse repeat purchase behaviour.
* Identify top-performing products.
* Explore product associations using Market Basket Analysis.
* Understand customer retention through Cohort Analysis.

## Dataset Overview

The project uses an online retail transactional dataset containing information such as:

* Invoice number
* Product stock code
* Product description
* Quantity purchased
* Invoice date
* Unit price
* Customer ID
* Country

After the initial data preparation and filtering, the dataset contains:

| Metric                      |        Result |
| --------------------------- | ------------: |
| Transaction records         |       524,878 |
| Unique customers            |         4,338 |
| Unique products (StockCode) |         3,922 |
| Total sales                 | 10,642,110.80 |

## Project Workflow

### 1. Data Loading & Preprocessing

* Loaded the Excel dataset using Pandas.
* Removed duplicate records.
* Filtered cancelled invoices.
* Removed transactions with non-positive quantities or prices.
* Handled missing product descriptions.
* Created a sales column using Quantity × UnitPrice.

### 2. Exploratory Data Analysis (EDA)

* Analysed overall sales and customer statistics.
* Explored geographical sales distribution.
* Investigated sales and purchasing trends.

### 3. RFM Customer Segmentation

Applied Recency, Frequency, and Monetary analysis to understand customer purchasing behaviour and group customers based on their value and activity.

### 4. Repeat Purchase Behaviour

Investigated how frequently customers return and make additional purchases.

### 5. Product Performance Analysis

Analysed product-level sales and identified important products based on purchasing performance.

### 6. Market Basket Analysis

Explored product associations to understand which products are purchased together.

### 7. Cohort Retention Analysis

Analysed customer retention patterns by grouping customers according to their first purchase period.

## Technologies & Libraries

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook / Google Colab

## Key Learning Outcomes

* Data cleaning and preprocessing
* Exploratory data analysis
* Customer segmentation using RFM
* Retail and purchasing behaviour analysis
* Product association analysis
* Cohort-based customer retention analysis
* Data visualisation and business insight generation

## Repository Structure

```text
ecommerce-customer-analytics-segmentation/
│
├── dataset/
│   └── Online Retail.xlsx
│
├── notebooks/
│   └── ecommerce_customer_analytics.ipynb
│
├── README.md
└── requirements.txt
```

## Future Improvements

* Build an interactive Power BI dashboard.
* Develop customer lifetime value analysis.
* Apply machine learning for customer clustering.
* Create predictive models for customer churn.
* Develop a recommendation system based on product associations.

---

**Author:** Fazil Kt

**GitHub:** [fazilkt2003-commits](https://github.com/fazilkt2003-commits)
