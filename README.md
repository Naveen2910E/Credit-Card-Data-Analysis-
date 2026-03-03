# Credit-Card-Data-Analysis-

Credit Card Data Analysis
A comprehensive exploratory data analysis (EDA) project on credit card customer behavior, spending patterns, repayment trends, and bank profitability — built using Python and key data science libraries.

📌 Project Overview
This project analyzes credit card data across three datasets — Customer Acquisition, Spend, and Repayment — to uncover actionable insights about customer demographics, spending behavior, product performance, and bank revenue. The analysis follows a structured data pipeline: ingestion → cleaning → transformation → analysis → visualization.

🗂️ Datasets Used
DatasetDescriptionCustomer Acquisition.csvCustomer demographics, credit limits, and product typesspend.csvMonthly transaction-level spend data by category and cityRepayment.csvMonthly repayment amounts per customer

🛠️ Tech Stack

Language: Python 3.x
Libraries: pandas, numpy, matplotlib, seaborn
Environment: Jupyter Notebook


🔍 Analysis Performed
🧹 Data Cleaning & Preprocessing

Detected and handled null values across all three datasets
Replaced invalid age values (age < 18) with the mean age
Capped spend amounts exceeding the per-transaction limit at 50% of the customer's limit
Capped repayment amounts exceeding the credit limit at the limit value
Dropped irrelevant/unnamed columns from the Repayment dataset

📊 Exploratory Data Analysis (EDA)

Distinct customer count and distinct spend categories
Average monthly spend and average monthly repayment by customers
Monthly bank profit calculation using a 2.9% interest rate on positive net repayments
Top 5 product types by transaction frequency
City-wise maximum spend identification
Age group segmentation (Teen / Young Adult / Adult / Middle Age / Senior) and spend analysis
Top 10 customers by total repayment amount

📈 Visualizations

City-wise yearly spend breakdown by product (grouped bar chart)
Monthly city-wise total spend comparison
Yearly spend trend on Air Tickets
Monthly spend per product (seasonality analysis)

🔄 Dynamic Repayment Reporting

Parameterized output() function to generate pivot tables for repayment data filtered by:

Frequency: Monthly / Yearly
Product: Gold / Platinum / Silver




💡 Key Business Insights

Identifies which cities drive the highest card spend, enabling targeted regional campaigns
Highlights high-value customers for loyalty and retention programs
Reveals seasonal spending patterns per product category to optimize promotional timing
Quantifies monthly bank profit to assess interest revenue by period
Pinpoints top spending age groups to inform product design and marketing segmentation


📁 Project Structure
Credit-Card-Data-Analysis/
│
├── Credit_Card_Data_Analysis.ipynb   # Main analysis notebook
├── Customer Acquisition.csv          # Customer data
├── spend.csv                         # Spend transaction data
├── Repayment.csv                     # Repayment data
└── README.md                         # Project documentation
