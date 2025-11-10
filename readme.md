# 📊 Hartford Real Estate Sales Analysis & Dashboard

This project delivers a **complete, end-to-end analysis** of residential property sales in **Residential property sales in Hartford, Connecticut (from October 2020 to September 2024)**.  

It begins with raw data from the City of Hartford Assessor's Office, details a **comprehensive cleaning and preparation process**, and concludes with a **dynamic, interactive Power BI dashboard** for market analysis.

---

## 🗂️ Project Files

| File Name | Description |
|------------|-------------|
| **`Real_Estate_Sales_Raw.csv`** | Original, untouched data dump (~7,000 property sales records). |
| **`Real_Estate_Sales_Cleaned.csv`** | Cleaned, analysis-ready dataset (~5,000 clean records) with standardized columns and corrected data types. |
| **`Real_Estate_Sales_Dashboard.pbix`** | Final Power BI project file containing the data model, DAX measures, and all visuals. |
| **`RealEstateTheme.json`** | Custom Power BI theme file ensuring consistent colors and branding. |

---

## ⚙️ Data Pipeline: From Raw to Ready

The project followed a **three-stage process** to transform raw data into actionable insights.

### 1️⃣ Raw Data
- Began with `Real_Estate_Sales_RAW.csv`.  
- Contained inconsistencies, missing values, and redundant columns unsuitable for direct analysis.

---

### 2️⃣ Data Cleaning & Preparation

**Key transformations included:**

#### 🧹 Column Removal
- Dropped unnecessary columns (e.g., internal IDs, blank fields).

#### 🧭 Standardization
- Formatted `SaleDate` to `YYYY-MM-DD`.  
- Standardized text fields (e.g., title-case owner names).

#### 🔄 Transformation
- Combined `FirstName` and `LastName` → `OwnerFullName`.

#### 🚫 Error Handling
- Removed rows with null or zero values for key fields (`SalePrice`, `TotalFinishedArea`).  
- Corrected missing or illogical values in numeric fields.

---

### 3️⃣ Data Visualization & Dashboarding
- Loaded `Real_Estate_Sales_Cleaned.csv` into **Power BI Desktop**.  
- Established **data model relationships**.  
- Created **DAX measures** for:
  - `Total Revenue`
  - `Total Sales`
  - `Median Sale Price`
  - `YTD Growth %`
- Applied **custom Power BI theme** (`RealEstateTheme.json`) for a consistent, professional UI.

---

## 📊 Dashboard Overview & Key Visuals

The final **Power BI dashboard** offers an **interactive view** of the Hartford real estate market.

> ![Dashboard Screenshot](./images/dashboard-preview.png)

---

### 📈 Key Metrics (KPIs)

| Metric | Value |
|---------|-------:|
| **Total Revenue** | 5.84 B |
| **Total Sales** | 4,397 |
| **Median Sale Price** | 240 K |
| **YTD Growth %** | −36.0 % |

---

### 📉 Interactive Charts

- **Revenue & Sales Trend by Year** → Combo chart showing revenue/sales fluctuation over time.  
- **Sales by Property Type** → Donut chart (One Family, Condominium, Two Family, etc.).  
- **Top 5 Streets by Revenue** → Bar chart identifying high-value streets.  
- **Total Sales by Price Range** → Column chart by price brackets (e.g., Below 100K, 100K–200K).

---

### 🔎 Interactive Slicers
Users can dynamically filter the dashboard by:

- **Year**  
- **Property Type**  
- **Owner Segment** → (High-Value / Mid-Range / Small)

---

## 🛠️ Skills Demonstrated

- Data Cleaning & Preprocessing (Excel, Power Query)  
- Data Transformation & Normalization  
- Data Visualization (Power BI)  
- Dashboard Design & UI/UX  
- DAX (Data Analysis Expressions)  
- Business Intelligence & Analytical Thinking  

---

## 🚀 How to Use

1. Open **`Real_Estate_Sales_Dashboard.pbix`** in **Power BI Desktop**.  
2. Use the **slicers** and **charts** to explore the data interactively.  
3. Review **`Real_Estate_Sales_Cleaned.csv`** for the final dataset structure.  

---

## 🧾 Data Source & License

- **Dataset:** [Real Estate Sales (10/01/2020 to Current) – Data.gov](https://catalog.data.gov/dataset/real-estate-sales-10012020-to-current)  
- **Publisher:** City of Hartford Assessor’s Office  
- **Host Platform:** [Data.gov](https://catalog.data.gov/)  
- **License:** Public domain / Open Government Data (no restrictions on reuse) 
