# 📚 Data Dictionary – Zomato Restaurant Analytics

This document describes the structure and meaning of the datasets used in the Zomato Power BI dashboard.

---

# 📁 Dataset 1: Restaurants (Sheet1)

## 🔹 Overview

This dataset contains detailed information about restaurants, including location, cuisine, pricing, and customer engagement metrics.

---

## 📊 Columns Description

| Column Name          | Description                                        |
| -------------------- | -------------------------------------------------- |
| RestaurantID         | Unique identifier for each restaurant              |
| RestaurantName       | Name of the restaurant                             |
| CountryCode          | Numeric code representing the country              |
| City                 | City where the restaurant is located               |
| Address              | Full address of the restaurant                     |
| Locality             | Area/local region of the restaurant                |
| LocalityVerbose      | Detailed locality description                      |
| Longitude            | Geographic longitude coordinate                    |
| Latitude             | Geographic latitude coordinate                     |
| Cuisines             | Combined list of cuisines offered                  |
| Cuisines 1           | Primary cuisine of the restaurant                  |
| Currency             | Currency used in the country                       |
| Has_Table_booking    | Indicates if table booking is available (Yes/No)   |
| Has_Online_delivery  | Indicates if online delivery is available (Yes/No) |
| Is_delivering_now    | Indicates if delivery is currently available       |
| Switch_to_order_menu | Indicator for ordering feature availability        |
| Price_range          | Price category (relative scale)                    |
| Average_Cost_for_two | Estimated cost for two people                      |
| Votes                | Number of user votes (engagement metric)           |
| Rating               | Average user rating (scale: 0–5)                   |
| Datekey_Opening      | Opening date of the restaurant                     |

---

## ⚙️ Notes

* `Cuisines 1` is used for primary cuisine analysis after simplifying multi-cuisine data
* `Price_range` represents relative affordability (lower to higher range)
* `Votes` is used as a proxy for customer engagement
* Geographic columns (`Latitude`, `Longitude`) enable location-based analysis

---

# 📁 Dataset 2: Countries (Sheet2)

## 🔹 Overview

This dataset serves as a lookup table for mapping country codes to country names.

---

## 📊 Columns Description

| Column Name  | Description                        |
| ------------ | ---------------------------------- |
| countryID    | Unique identifier for each country |
| country name | Name of the country                |

---

## 🔗 Data Relationship

* `Sheet1[CountryCode]` → `Sheet2[countryID]`
* Relationship Type: **Many-to-One**

---

## 🧠 Notes

* This structure follows a **relational data model**
* Avoids duplication of country names in the main dataset
* Enables efficient country-level filtering and analysis

---

# 🚀 Purpose

This structured dataset enables:

* City-wise and country-wise restaurant analysis
* Cuisine-based insights
* Pricing and affordability analysis
* Customer engagement tracking through votes and ratings

---
