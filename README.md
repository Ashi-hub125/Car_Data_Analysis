# 🚗 Car Dataset – Exploratory Data Analysis (EDA)

This project focuses on exploring a car resale dataset to understand **factors affecting car prices**, **sales trends**, and **market insights** using Python and Matplotlib.

---

## 📂 Dataset Overview
- **File:** `Cars_Dataset_1200.csv`
- **Records:** 1200
- **Columns:**
  `Car_Name`, `Brand`, `Year`, `Selling_Price`, `Present_Price`,  
  `Kms_Driven`, `Fuel_Type`, `Seller_Type`, `Transmission`, `Owner`

🧩 Missing values are included in:
- `Selling_Price`
- `Kms_Driven`
- `Fuel_Type`

---

## 🧠 Data Processing
- Loaded dataset using **Pandas**
- Checked shape, data types, and null values  
- Handled missing and duplicate entries  
- Converted columns to proper data types  
- Cleaned outliers for better visuals

---

## 📊 EDA Insights
Performed descriptive analysis using **mean**, **median**, **mode**, and **standard deviation**.  
Explored relationships and correlations between numeric variables.

### 🔍 Key Analyses
- Cars sold per brand  
- Average selling price by brand and fuel type  
- Top 5 most sold car models  
- Correlation between `Selling_Price`, `Year`, and `Kms_Driven`

---

## 🎨 Visualizations (Matplotlib)
- 📈 **Line Chart:** Sales trend by year  
- 📦 **Box Plot:** Selling price vs fuel type  
- ⚫ **Scatter Plot:** Present price vs selling price  
- 📊 **Bar Chart:** Cars sold per brand  
- 🥧 **Pie Chart:** Fuel type distribution  

---

## 🧩 Libraries Used
```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
