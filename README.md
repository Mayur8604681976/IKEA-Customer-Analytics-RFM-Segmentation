# IKEA-Customer-Analytics-RFM-Segmentation
Completed end-to-end IKEA Customer Analytics project using Python, SQL, MySQL, and Power BI. Performed data cleaning, exploratory data analysis, customer segmentation using RFM analysis, sales performance analysis, and customer behavior analysis to generate actionable business insights through interactive dashboards.

## 📌 Project Overview

The IKEA Customer Analytics project is an end-to-end data analytics solution designed to understand customer purchasing behavior, evaluate sales performance, and identify valuable customer segments using retail transaction data.

This project uses Python, SQL, MySQL, and Power BI to transform raw transactional data into meaningful business insights.

The analysis focuses on customer segmentation through RFM (Recency, Frequency, Monetary) analysis, sales trends, customer purchasing patterns, and customer retention opportunities.

The ultimate goal is to support data-driven business decisions, improve customer engagement, and identify opportunities for business growth.

## 🎯 Project Objectives

- Analyze customer purchasing behavior and transaction patterns.
- Perform data cleaning and preprocessing.
- Conduct Exploratory Data Analysis (EDA).
- Implement RFM-based customer segmentation.
- Identify high-value, loyal, new, and at-risk customers.
- Analyze revenue and sales performance.
- Evaluate customer retention and potential churn risk.
- Create interactive Power BI dashboards.
- Generate meaningful business insights and recommendations.

## 🛠️ Tools & Technologies

| Technology | Application |
|---|---|
| Python | Data analysis and preprocessing |
| Pandas | Data manipulation and cleaning |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| SQL | Data querying and analysis |
| MySQL | Database management |
| Power BI | Interactive dashboards and reporting |
| Excel | Data inspection and supporting analysis |
| Jupyter Notebook | Development and analysis |

## 🔄 Project Workflow

### 1. Data Collection
- Imported the retail transaction dataset.
- Examined the dataset structure and available attributes.
- Identified relevant customer, product, transaction, and sales information.

### 2. Data Cleaning & Preprocessing
- Handled missing values and duplicate records.
- Identified invalid transactions and negative quantities.
- Converted data types into appropriate formats.
- Created calculated revenue fields.
- Prepared structured data for analysis.

### 3. Exploratory Data Analysis (EDA)
- Analyzed overall sales and revenue performance.
- Examined customer purchasing frequency.
- Identified product purchasing patterns.
- Explored geographical sales distribution.
- Evaluated transaction trends.

### 4. RFM Customer Segmentation

Implemented RFM analysis to understand customer value and purchasing behavior.

**Recency:** Measures how recently a customer made a purchase.

**Frequency:** Measures how often a customer makes purchases.

**Monetary:** Measures the total amount spent by a customer.

Based on RFM scores, customers are classified into segments such as:

- 🏆 Champions
- 💎 Loyal Customers
- 🆕 New Customers
- ⚠️ At-Risk Customers
- 🔍 Customers Needing Attention
- 📉 Lost Customers

### 5. SQL & MySQL Analysis

Used SQL queries to extract business insights and evaluate customer and sales performance.

Key analysis areas:

- Overall revenue and customer performance.
- Customer segment contribution.
- Top revenue-generating customers.
- Monthly sales performance.
- Country-wise revenue distribution.
- Customer retention and churn-risk analysis.

### 6. Power BI Dashboard

Developed an interactive business intelligence dashboard to present analytical findings and make business performance easier to understand.

The dashboard supports visual exploration of customer and sales performance through relevant KPIs, charts, and filters.

## 📊 Key Business Questions

1. Who are the most valuable customers?
2. Which customer segments contribute the most revenue?
3. What are the purchasing patterns of customers?
4. Which customers are potentially at risk of becoming inactive?
5. Which countries contribute significantly to sales?
6. How does revenue change over time?
7. How can customer retention be improved?

## 💡 Business Value

This project demonstrates how retail transaction data can support business decisions through:

- Identification of high-value customers.
- Better understanding of customer purchasing behavior.
- Customer segmentation for targeted marketing.
- Identification of potential customer churn risks.
- Improved visibility into sales performance.
- Data-driven customer retention strategies.
- Business intelligence reporting and visualization.

## 📁 Repository Structure

```text
IKEA-Customer-Analytics/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   └── Customer_Analytics.ipynb
│
├── sql/
│   ├── schema.sql
│   └── analysis_queries.sql
│
├── powerbi/
│   └── IKEA_Dashboard.pdf
│
├── images/
│   └── Dashboard_Screenshots/
│
├── docs/
│   └── Project_Documentation/
│
├── src/
│   └── data_cleaning.py
│
├── requirements.txt
├── README.md
└── .gitignore
```

*Note: Repository structure may be adjusted to match the actual uploaded project files.*

## 🚀 How to Run the Project

**Step 1: Clone the repository**

```bash
git clone https://github.com/YOUR-USERNAME/ikea-customer-analytics-rfm.git
```

**Step 2: Navigate to the project folder**

```bash
cd ikea-customer-analytics-rfm
```

**Step 3: Install the required Python libraries**

```bash
pip install -r requirements.txt
```

**Step 4: Open Jupyter Notebook**

```bash
jupyter notebook
```

**Step 5: Explore the analysis**

Open the project notebook and execute the cells to explore the data preparation, analysis, and customer segmentation.

**Step 6: Explore the SQL analysis**

Import the prepared data into MySQL and execute the provided SQL queries.

**Step 7: View the Power BI dashboard**

Open the supplied dashboard PDF or Power BI report to explore the visual analysis.

## 🧠 Skills Demonstrated

- Data Analytics
- Data Cleaning & Preprocessing
- Exploratory Data Analysis
- Customer Segmentation
- RFM Analysis
- Python Programming
- SQL & MySQL
- Power BI Dashboard Development
- Data Visualization
- Business Intelligence
- Customer Behavior Analysis
- Business Problem Solving
- Data-Driven Decision Making

## 👨‍💻 About the Author

**Mayur Pandey**

Aspiring Data Analyst | Data Analytics | Python | SQL | Power BI | Business Intelligence

B.Tech in Computer Science & Engineering

Passionate about transforming raw data into meaningful insights and solving real-world business problems through data analytics.

🔗 **GitHub:** https://github.com/YOUR-USERNAME

💼 **LinkedIn:** https://www.linkedin.com/in/YOUR-LINKEDIN/

---

⭐ If you find this project useful, consider giving this repository a star!

**Project Status: Completed** ✅

*Developed for learning, practical data analytics experience, and portfolio demonstration.*
