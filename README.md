# customer_behavior_analysis
Customer Behavior Analysis
An end-to-end data analytics project that explores customer purchasing
behavior using Python, PostgreSQL, and Power BI. The workflow covers
data cleaning, SQL-based analysis, and interactive dashboard
development.
Project Overview
The goal of this project is to transform raw customer data into useful
business insights. The data is cleaned and prepared with Python,
analyzed using SQL queries in PostgreSQL, and presented through a Power
BI dashboard.
Tools & Technologies
- Python -- data cleaning and preprocessing
- Pandas -- data manipulation
- Jupyter Notebook -- Python analysis workflow
- PostgreSQL -- data storage and SQL analysis
- SQLAlchemy -- connecting Python to PostgreSQL and loading data
- Power BI -- interactive dashboard and visualizations
Project Workflow
1. Data Cleaning with Python
Used Python and Pandas to prepare the customer dataset for analysis.

Typical preparation tasks include: - Inspecting the dataset and its
columns - Checking missing values and duplicate records - Reviewing and
correcting data types where required - Preparing the cleaned DataFrame
for database loading
Add the exact cleaning steps you performed in your notebook so this
section reflects your implementation.

2. Loading Data into PostgreSQL
Connected Python to PostgreSQL using SQLAlchemy and loaded the cleaned
DataFrame into a database table.

Example of the loading approach:
from sqlalchemy import create_engine
from sqlalchemy.engine import URL

url = URL.create(
    drivername="postgresql+psycopg2",
    username="YOUR_USERNAME",
    password="YOUR_PASSWORD",
    host="localhost",
    port=5433,
    database="customer_behavior"
)

engine = create_engine(url)

df.to_sql(
    "customer",
    engine,
    if_exists="replace",
    index=False
)
Note: Replace the connection details with your own local PostgreSQL
configuration. Do not commit database passwords or other credentials to
GitHub.
3. Data Analysis Using SQL
Used PostgreSQL queries to analyze customer behavior and answer business
questions.

Analysis areas represented in the project include: - Customer
segmentation based on previous purchases (New, Returning, and Loyal) -
Identifying the top 3 most purchased products within each category -
Comparing revenue across product categories - Exploring customer
purchasing patterns and age groups

SQL techniques used include: - SELECT, WHERE, and ORDER BY -
Aggregate functions such as COUNT() and AVG() - GROUP BY and
HAVING - CASE expressions for customer segmentation - Common Table
Expressions (CTEs) - Window functions such as RANK() for ranking
products within categories
4. Power BI Dashboard
Created an interactive Customer Behavior Dashboard to present key
metrics and comparisons.

The dashboard includes:
- Number of Customers -- customer count
- Average Purchase Amount -- average purchase amount
- Average Review Rating -- average customer review rating
- Subscription Status -- breakdown of subscription status
- Revenue by Category -- category-level revenue comparison
- Sales by Category -- sales comparison across categories
- Revenue by Age Group -- revenue across customer age groups
- Sales by Age Group -- sales across customer age groups
Interactive slicers shown in the dashboard: - Subscription Status -
Gender - Category - Shipping Type
Dashboard Preview
Add your Power BI dashboard screenshot to the repository (for example,
save it as images/customer_behavior_dashboard.png) and the image will
appear here:

Repository Structure
A suggested structure for organizing the project:
customer-behavior-analysis/
│
├── data/
│   └── README.md                 # Dataset information; add data only if permitted
│
├── notebooks/
│   └── data_cleaning.ipynb       # Python data cleaning notebook
│
├── sql/
│   └── analysis_queries.sql      # PostgreSQL analysis queries
│
├── powerbi/
│   └── customer_behavior_dashboard.pbix
│
├── images/
│   └── customer_behavior_dashboard.png
│
└── README.md
Adjust the filenames and folders to match the files in your actual
repository.
Key Learning Outcomes
- Cleaning and preparing data with Python and Pandas
- Connecting Python applications to PostgreSQL using SQLAlchemy
- Writing SQL queries to answer business questions
- Applying CTEs and window functions for analytical tasks
- Designing an interactive dashboard in Power BI
- Communicating data insights through visualizations
How to Explore the Project
1. Open the Jupyter Notebook and run the data preparation steps.
2. Configure your PostgreSQL connection and load the cleaned dataset.
3. Run the SQL queries in PostgreSQL.
4. Open the Power BI .pbix file to explore the dashboard. If
   prompted, configure the data source connection.
Author
Ravi Kumar
This project was created for hands-on practice in data analytics,
covering the workflow from data preparation to SQL analysis and
dashboard reporting.
