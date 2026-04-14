# 🍴 Zomato Restaurant Analytics Dashboard (Power BI)

## 🚀 Project Overview

This project presents a comprehensive analysis of Zomato’s restaurant ecosystem during its rapid growth phase (2012–2018), covering **9,500+ restaurants across 15 countries**.

The dashboard focuses on understanding:

* Market concentration
* Digital adoption trends
* Customer behavior
* Platform evolution from discovery to delivery

---

## 🎯 Business Objective

To analyze Zomato’s early-stage ecosystem and derive actionable insights for:

* Platform growth strategy
* Restaurant partner optimization
* Customer experience improvement

---

## 🛠️ Tools & Technologies

* Power BI
* Power Query (Data Cleaning & Transformation)
* DAX (KPI Calculations & Metrics)

---

## 📊 Dashboard Overview

This is a **single-page analytical dashboard** designed to provide a holistic view of:

* Restaurant distribution across cities
* Online delivery adoption
* Table booking availability
* Ratings and customer engagement
* Cuisine distribution

---

## 📈 Key Business Insights

### 🌍 1. The "NCR Hub" Strategy

* Zomato’s ecosystem is heavily concentrated in **India’s NCR region**:

  * New Delhi: 5,473 restaurants
  * Gurgaon: 1,118
  * Noida: 1,080

* Other cities show significantly lower presence (e.g., Faridabad: 251)

👉 Indicates a **hyper-local growth strategy** with strong dependency on metro hubs

👉 **Opportunity:** Expansion into Tier-2 cities during rising smartphone adoption

---

### 📦 2. Transition from Discovery to Delivery

* **74.34% of restaurants were NOT enabled for online delivery**
* Only **25.66% were early adopters**

👉 Zomato was primarily a **discovery platform** during this period

👉 Represents a major **business pivot opportunity** toward food delivery

---

### 🍽️ 3. Table Booking as a Premium Feature

* Only **12.1% of restaurants offered table booking**

👉 Indicates:

* Feature was exclusive / premium
* Limited adoption across platform

👉 With **low average rating (2.89)**, enhanced features could improve user experience

---

### ⭐ 4. Brand Standardization vs Local Cafés

* Global brands outperform local players:

  * McDonald’s: 3.36 rating
  * Cafe Coffee Day: 2.61 rating

👉 Consumers preferred:

* Consistency
* Speed
* Reliability

👉 Over traditional café experience

---

## 🚀 Strategic Action Plan

### 🎯 For Zomato Growth Teams

| Objective        | Action                                               |
| ---------------- | ---------------------------------------------------- |
| Monetization     | Onboard the 74% of restaurants not offering delivery |
| Platform Trust   | Improve quality control for low-rated chains         |
| Market Expansion | Focus on Tier-2 cities (e.g., Faridabad, Ghaziabad)  |

---

### 🍴 For Restaurant Partners

| Objective                | Action                                                  |
| ------------------------ | ------------------------------------------------------- |
| Digital Adoption         | Enable online delivery to stay competitive              |
| Performance Benchmarking | Learn from standardized brands (e.g., McDonald’s model) |
| Customer Experience      | Improve consistency and service quality                 |

---

## 🧱 Data Modeling

The dataset was structured using a **relational model**:

* Main dataset: Restaurant data
* Lookup table: Country mapping

**Relationship:**

```
Sheet1[CountryCode] → Sheet2[countryID]
```

👉 Many-to-One relationship enabling:

* Country-level analysis
* Scalable and normalized data structure

---

## 📂 Project Structure

```
📦 zomato-analysis-dashboard
 ┣ 📂 assets/                     
 ┃ ┣ dashboard.png
 ┣ 📂 data/                       
 ┃ ┗ 📂 raw/                      
 ┃ ┃ ┣ zomato_data.csv
 ┣ 📂 logic/                      
 ┃ ┣ dax_measures.md             
 ┃ ┗ power_query_steps.md         
 ┣ 📂 docs/                       
 ┃ ┗ data_dictionary.md           
 ┣ Zomato_Dashboard.pbix        
 ┣ .gitignore                     
 ┗ README.md
```

---

## 📸 Dashboard Preview

![alt text](assets/dashboard.png)

---

## 🧠 Technical Highlights

* Data cleaning and transformation using Power Query
* Column reduction based on data quality (90%+ missing values)
* Relational data modeling (fact + dimension tables)
* DAX-based KPI calculations
* Business-driven dashboard design

---

## 🎯 Key Takeaway

This project demonstrates how raw restaurant data can be transformed into **actionable business insights**, highlighting:

* Platform growth opportunities
* Monetization gaps
* Customer behavior trends

---

## 🚀 Future Improvements

* Real-time data integration
* Advanced segmentation (customer cohorts, cuisine clusters)
* Predictive modeling for restaurant success

---
