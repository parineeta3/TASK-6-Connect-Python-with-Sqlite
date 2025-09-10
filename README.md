📊 Sales Data Analysis with Python & SQLite
🔹 Project Overview

This project was completed as part of my internship task. It demonstrates how to connect Python with a SQLite database, run SQL queries to analyze sales data, and visualize the results with Matplotlib.

The goal was to practice an end-to-end data workflow:

Storing and managing data in a database

Using SQL for data analysis

Loading results into Pandas for tabular view

Visualizing insights with bar charts

🔹 Tools Used

Python 3

SQLite3 (default with Python)

Pandas

Matplotlib

Jupyter Notebook

🔹 Database Schema

The database file is sales_data.db with one table:

sales

Column	Type	Description
product	TEXT	Name of the product
quantity	INT	Units sold
price	REAL	Price per unit
🔹 Steps Performed

Connected to SQLite database

Inserted and checked sample sales records

Queried sales table to calculate:

Total units sold per product

Total revenue per product

Loaded results into Pandas for easy tabular view

Visualized sales and revenue insights using bar charts

🔹 Example Output

SQL Query Result:

product	total_sold	total_revenue
Laptop	8	400000
Phone	17	255000
Tablet	6	120000

Visualization (Revenue by Product):
📊 Bar chart comparing revenue across products

🔹 Future Improvements

Add more tables (customers, orders, regions)

Automate data loading from CSV/Excel

Create an interactive dashboard version in Power BI or Tableau
