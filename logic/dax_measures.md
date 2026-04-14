# 📊 DAX Measures Documentation – Zomato Restaurant Analytics

This document outlines all the DAX measures used in the Power BI dashboard for analyzing restaurant data from Zomato.

---

# 📁 Dataset 1: Restaurants (Sheet1)

## 🔢 Core KPIs

### Average Rating

```DAX id="z1a9k2"
Avg_Rating = AVERAGE(Sheet1[Rating])
```

### Total Cities

```DAX id="q8m4xp"
Cities = DISTINCTCOUNT(Sheet1[City])
```

### Total Restaurants

```DAX id="b7r3tn"
Restaurants = DISTINCTCOUNT(Sheet1[RestaurantID])
```

### Total Cuisines

```DAX id="f6k2wd"
Total_Cuisines = DISTINCTCOUNT(Sheet1[Cuisines 1])
```

### Total Votes

```DAX id="n5p9ls"
Total_Votes = SUM(Sheet1[Votes])
```

---

# 📁 Dataset 2: Countries (Sheet2)

## 🌍 Geographic Coverage

### Total Countries

```DAX id="x2c8je"
COUNTRIES = DISTINCTCOUNT(Sheet2[countryID])
```

---

# 🧠 Notes

* `AVERAGE` is used to calculate overall restaurant rating performance
* `DISTINCTCOUNT` ensures unique counts for cities, restaurants, cuisines, and countries
* `SUM` is used to aggregate total customer engagement via votes
* Measures are designed to support high-level KPIs and filtering across dimensions like city, cuisine, and country

---

# 🚀 Purpose

These measures power the dashboard's:

* KPI cards (ratings, restaurants, cities)
* Geographic analysis
* Cuisine diversity insights
* Customer engagement tracking

---
