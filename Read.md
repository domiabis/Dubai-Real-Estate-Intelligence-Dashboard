# 🏙️ Dubai Real Estate Intelligence Dashboard  
### *A Power BI Project by Dominick Abis*

---

## 📘 Project Overview
The **Dubai Real Estate Intelligence Dashboard** is a Power BI project that analyzes property prices, sizes, and trends across various neighborhoods in Dubai.  
It provides actionable insights for **real estate investors**, **agents**, and **analysts** by visualizing patterns in price per square foot, property type, and location.

---

## 🎯 Objectives
- Identify **price patterns** across neighborhoods and property types.  
- Categorize properties into **High-End, Mid-Range, and Budget** segments.  
- Analyze the relationship between **property age** and **market value**.  
- Build an **interactive dashboard** to support real estate decision-making.

---

## 🧩 Data Preparation (Power Query)
The dataset (`housing_price_dataset.csv`) was imported into Power BI and cleaned using **Power Query**.

### 🔹 Steps Performed:
1. Removed missing and duplicate records.  
2. Converted data types (Price → Decimal, Bedrooms → Whole Number).  
3. Added calculated columns:
   ```powerquery
   price_per_sqft = price / size
   property_age = 2025 - year_built
   listing_category =
       if [price] > 2000000 then "High-End"
       else if [price] > 800000 then "Mid-Range"
       else "Budget"



📊 Dashboard Design

The dashboard contains two main pages built in Power BI Desktop:

🖥️ Page 1: Key Metrics & Neighborhood Insights

KPIs:

Total Listings

Average Price

Average Size (sqft)

Highest Priced Property

Average Price per Sqft

Visuals:

Bar Chart: Average Price by Property Type

Stacked Column Chart: Listings by Bedrooms & Category

Map: Average Price by Neighborhood

Insights:

Suburban neighborhoods have the most listings.

Urban areas show the highest price per sqft.

Mid-Range properties dominate the Dubai market.

🖼️ Page 2: Developer & Price Trends

Visuals:

Tree Map: Listings by Developer & Property Type

Line Chart: Average Price by Year Built

Slicers: Bedrooms, Price Range, Listing Category