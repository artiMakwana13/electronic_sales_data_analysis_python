#  Sales Performance Analysis

## Overview  
This project focuses on analyzing **sales performance** to identify key trends, revenue drivers, and improvement areas across products and time periods.  
It demonstrates an end-to-end analytics workflow — from **data loading and cleaning in Python**, through **exploratory analysis**, to generating insights and visualizations improving **business decisions**.

---

## Dataset  
- **Source:** ![Access Dataset here](/sales_data) 
- **Format:** CSV / Excel  
- **Description:** Contains sales data including product price, order date, quantity.  
- **Size:** *[e.g., 186850 rows × 6 columns]*  

---

## Tools & Technologies  

| Category | Tools Used |
|-----------|-------------|
| **Programming** | Python (Pandas, NumPy, Matplotlib, Seaborn) |
| **Visualization** | Matplotlib / Seaborn |
| **Environment** | Jupyter Notebook |

---

## Project Steps  

### Data Loading  
- Imported the raw sales dataset using **Pandas**.  
- Inspected column names, data types, and structure.  

### Data Cleaning  
- Removed missing and duplicate entries.  
- Standardized column names and formatted dates.  
- Calculated new fields such as *Total Sales* for each product, calculated *Month" from each order date.

### Exploratory Data Analysis (EDA)  
- Performed statistical summaries to understand distribution and variance.  
- Identified **top-performing products**, **regions**, and **time periods**.  
- Used **Matplotlib** and **Seaborn** for visualizing trends and patterns in:
  - Sales by product 
  - City with highest number of sales 
  - Sales by month
  - Customer purchase behavior  

### Data Visualization & Insights  
- Created visual charts showing:
  -  Monthly sales trends  
  -  Top-selling products and categories  
  -  Regional performance comparison  
  -  Most sold product
  -  behavioral and time-based sales pattern