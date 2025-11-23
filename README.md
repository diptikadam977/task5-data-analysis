Overview

This task was completed in VS Code using Python, Pandas and Matplotlib.
The goal was to upload a CSV file, analyze the data and create visualizations inside a Jupyter Notebook inside VS Code.

Files Included

task5_analysis.ipynb – Jupyter notebook with analysis

sales.csv – Sample dataset

README.md – Project explanation

Tools Used

VS Code

Python 3

Pandas

Matplotlib

VS Code Jupyter Notebook Extension

Steps Performed
1. Import Libraries
import pandas as pd
import matplotlib.pyplot as plt

2. Load CSV File
df = pd.read_csv("sales.csv")
df.head()

3. Add Total Column
df["Total"] = df["Quantity"] * df["Price"]
df.head()

4. Category-wise Sales
category_sales = df.groupby("Category")["Total"].sum()
category_sales

5. Bar Chart
category_sales.plot(kind="bar")
plt.title("Category Wise Sales")
plt.ylabel("Total Sales")
plt.xlabel("Category")
plt.show()

6. Top 5 Best-Selling Products
df.groupby("Product")["Total"].sum().sort_values(ascending=False).head()

How to Run This Project in VS Code

Open VS Code

Open the project folder

Open the file task5_analysis.ipynb

On the top right, choose Select Kernel → Python

Run each cell one by one

Graphs and results appear instantly

Conclusion

This task includes:

Loading a dataset

Cleaning and preparing data

Performing analysis

Creating charts

Finding best selling products