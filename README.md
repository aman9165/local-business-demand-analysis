# 🍽️ Local Business Demand Analyzer

## 📊 Overview

This project analyzes Zomato restaurant data to identify business opportunities and market trends. The goal is to find the best locations for opening new restaurants based on demand and competition.

## 🔧 Tools Used

* Python (Pandas)
* Jupyter Notebook

## 📊 Project Workflow

1. Data Collection (Zomato Dataset)
2. Data Cleaning (Handled missing values, cleaned rate & cost columns)
3. Data Analysis (Location trends, cost vs rating, demand-supply gap)
4. Business Insights (Identified low competition areas)

## 🧹 Data Cleaning Process

The raw dataset contained multiple inconsistencies and missing values. The following steps were performed:

* Removed unnecessary columns such as URL, address, phone, reviews, and menu items to reduce noise.
* Handled missing values in columns like `rate`, `location`, and `cost`.
* Cleaned the `rate` column by removing text values like "NEW" and "-" and converting ratings (e.g., 4.1/5) into numeric format.
* Converted the `approx_cost(for two people)` column into a numeric format by removing commas and converting it into float values.
* Renamed columns for better readability (e.g., cost column).
* Ensured correct data types for analysis.

## 📊 Data Analysis Approach

After cleaning the data, the following analysis was performed:

* Identified top locations with the highest number of restaurants (high competition areas).
* Identified locations with very few restaurants (low competition areas).
* Performed cost vs rating analysis to understand pricing vs quality relationship.
* Grouped and aggregated data using Pandas.

## 📈 Key Insights

* Premium restaurants (₹3000+) have higher ratings (~4.3+).
* Budget restaurants show varied performance.
* Areas like Peenya, Jakkur, and Rajarajeshwari Nagar have low competition.
* High-density areas indicate strong competition.

## 💡 Business Recommendation

Low competition areas such as Peenya and Jakkur are ideal for starting new restaurants due to less competition and potential demand.

## 🧠 Skills Demonstrated

* Data Cleaning
* Data Analysis
* Data Transformation
* Business Insight Generation
* Problem Solving

## 🚀 Author

Aman
