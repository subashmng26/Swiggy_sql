Swiggy Sales Data Analysis using MySQL
📌 Overview

This project analyzes Swiggy order data using MySQL.
The objective is to perform data cleaning, transformation, and exploratory data analysis (EDA) using SQL queries.

The project demonstrates:

Data cleaning techniques

Aggregate functions

GROUP BY analysis

Revenue insights

Order trends

Business-driven SQL queries

📂 Dataset

The dataset used: Swiggy_Data.csv

It contains:

Order details

Restaurant information

Pricing

Ratings

Location data

Revenue-related attributes

🛠 Tools Used

MySQL

MySQL Workbench

CSV Dataset

⚙️ How to Run

Clone this repository.

Place Swiggy_Data.csv inside the project folder.

Create a database in MySQL.

Use the following command to import data:

LOAD DATA LOCAL INFILE 'Swiggy_Data.csv'
INTO TABLE swiggy_data
FIELDS TERMINATED BY ','
ENCLOSED BY '"'
LINES TERMINATED BY '\n'
IGNORE 1 ROWS;

Make sure LOCAL INFILE is enabled in MySQL settings.

📊 Key Analysis Performed

Total Revenue Analysis

City-wise Order Distribution

Restaurant Performance

Average Ratings Analysis

Most Ordered Categories

Pricing Insights

Trend-based Aggregations

🎯 Project Objective

To apply SQL in a real-world business dataset and extract meaningful insights useful for food delivery platforms.

📌 Skills Demonstrated

SQL Data Cleaning

Aggregate Functions (SUM, AVG, COUNT)

GROUP BY & HAVING

Subqueries

Business Analysis Thinking

Data Interpretation

🚀 Future Improvements

Visualization using Power BI / Tableau

Python-based EDA

Dashboard Creation

Advanced Query Optimization
