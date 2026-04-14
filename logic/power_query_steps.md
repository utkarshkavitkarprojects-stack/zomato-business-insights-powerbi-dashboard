# ⚙️ Power Query Data Cleaning Steps – Zomato Restaurant Analytics

This document outlines the data cleaning and transformation steps performed using Power Query in Power BI for the Zomato dataset.

The dataset consists of two sheets:

* Sheet1: Restaurant Data
* Sheet2: Country Mapping Data

---

# 📁 Dataset 1: Restaurants (Sheet1)

## 🔹 Data Source

* Excel file imported into Power BI
* Sheet: `Sheet1`

---

## 🧹 Data Cleaning & Transformation Steps

### 1. Initial Preparation

* Loaded data from Excel workbook
* Promoted first row as headers

---

### 2. Data Type Conversion

Converted columns to appropriate data types:

* `RestaurantID` → Integer
* `RestaurantName` → Text
* `CountryCode` → Integer
* `City` → Text
* `Address` → Text
* `Locality` → Text
* `LocalityVerbose` → Text
* `Longitude` → Decimal
* `Latitude` → Decimal
* `Cuisines` → Text
* `Currency` → Text
* `Has_Table_booking` → Text
* `Has_Online_delivery` → Text
* `Is_delivering_now` → Text
* `Switch_to_order_menu` → Text
* `Price_range` → Integer
* `Votes` → Integer
* `Average_Cost_for_two` → Integer
* `Rating` → Decimal
* `Datekey_Opening` → Text

---

### 3. Column Reduction (Important Step)

Removed unnecessary and sparse columns:

- `Cuisines 2` to `Cuisines 8`  
- `Column21` (empty/unstructured column)  

👉 Columns with more than **90% missing values** were removed to:
- Reduce noise  
- Improve data quality  
- Simplify analysis  

👉 Retained only `Cuisines 1` for primary cuisine analysis

---

### 4. Data Standardization

* Ensured consistent data types across all fields
* Simplified dataset by keeping only relevant columns for analysis

---

### 5. Final Output

* Cleaned and optimized restaurant dataset
* Reduced dimensionality for better performance and clarity in dashboard

---

# 📁 Dataset 2: Country Mapping (Sheet2)

## 🔹 Data Source

* Excel file imported into Power BI
* Sheet: `Sheet2`

---

## 🧹 Data Cleaning & Transformation Steps

### 1. Initial Preparation

* Loaded data from Excel workbook
* Promoted first row as headers

---

### 2. Column Renaming & Typing

* `countryID` → Integer
* `country name` → Text

---

### 3. Final Output

* Clean lookup table for country mapping
* Used for establishing relationship with restaurant dataset

---

# 🔗 Data Modeling

* Established a **many-to-one relationship**:

  `Sheet1[CountryCode] → Sheet2[countryID]`

* This enables:

  * Country-level filtering
  * Scalable and normalized data model
  * Avoidance of data redundancy

---

# 🧠 Key Highlights

* Efficient column reduction for performance optimization
* Clean separation of fact and dimension tables
* Proper data typing for accurate aggregations
* Implementation of relational data modeling

---

# 🚀 Purpose

These transformations ensure:

* Clean and structured data for visualization
* Accurate KPI calculations using DAX
* Scalable dashboard design aligned with real-world BI practices

---
