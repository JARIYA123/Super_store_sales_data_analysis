# 📊 Superstore Sales Data Analysis Project
## 📌 Project Overview

This project focuses on performing Data Cleaning, Feature Engineering, Exploratory Data Analysis (EDA) and Business Insight Generation using the Superstore Sales dataset. The objective is to analyze sales performance, delivery efficiency, and regional trends to support data-driven business decisions.

--------------------------------------------------
## 🎯 Objectives
* Clean and preprocess raw sales data.
* Handle datetime conversion and missing values.
* Perform exploratory data analysis (EDA).
* Generate business insights using visualizations.
* Analyze sales trends and shipping performance.
* Create engineered features for deeper analysis.

 -------------------------------------------------
 ## 🛠️ Technologies Used
* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook

-------------------------------------------------
## 📂 Dataset Information
Dataset contains:
* Order information
* Shipping details
* Regional sales data
* Product categories
* Customer details
Key columns used:
* Sales
* Order Date
* Ship Date
* Region
* State
* Category
* Sub-Category

---------------------------------------------------
## 🧹 Data Preprocessing
The following preprocessing steps were performed:

- Removed duplicate records
- Converted datetime columns into proper format
- Resolved regional datetime parsing issues (DD/MM/YYYY)
- Handled missing values
- Converted data types appropriately
- Generated new analytical features

 ---------------------------------------------
 ## ⚙️ Feature Engineering

Additional features created:
- 🔹 Travel Time
Calculated delivery duration between order and shipping dates.
- 🔹 Shipping Efficiency
Estimated operational efficiency using:
```python
Shipping_Efficiency = Sales / (Travel Time + 1)
```
- 🔹 Sales Category
Categorized sales into:
- Low
- Medium
- High
- Very High
-🔹 Delivery Type
Classified deliveries as:
- Fast
- Slow

-----------------------------------------------
## 📊 Exploratory Data Analysis (EDA)

The following analyses were performed:

Top 10 states by sales
Top 10 cities by sales
Regional sales comparison
Category-wise sales breakdown
Sub-category sales analysis
Monthly sales trend analysis
Correlation heatmap analysis
