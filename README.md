# 🌾 Crop Yield Prediction Using Data Analytics

**An Agricultural Data Analysis Project Using MySQL and Microsoft Power BI**

## 👩‍💻 Presented By

**PRIYA M**

---

## 📌 1. Project Overview

Crop Yield Prediction Using Data Analytics is a data analytics project designed to analyze agricultural production and crop yield patterns using historical agricultural data.

The project focuses on analyzing crop production across different states, districts, crop types, and agricultural seasons. It also explores the relationship between crop yield, annual rainfall, soil type, and soil pH.

MySQL is used for data storage, data preparation, and SQL-based analysis, while Microsoft Power BI is used to create interactive dashboards and visual reports.

The main goal is to transform raw agricultural data into meaningful insights that help users understand crop production patterns and agricultural trends.

---

## 🔄 2. Project Workflow

The following workflow illustrates the process of transforming raw agricultural data into meaningful insights using MySQL and Power BI.

```mermaid
flowchart TD
    A["Agricultural Dataset<br/>yeild_dataset.csv"] --> B["Data Inspection<br/>11 Columns"]
    B --> C["Data Preparation"]
    C --> D["MySQL Database"]
    C --> E["Power BI Power Query"]
    D --> F["SQL Data Cleaning<br/>and Analysis"]
    E --> G["Data Transformation<br/>and Preparation"]
    F --> H["Cleaned and Validated Data"]
    G --> H
    H --> I["Exploratory Data Analysis"]
    I --> J["Power BI Dashboard Development"]
    J --> K["Page 1<br/>Agriculture Overview"]
    J --> L["Page 2<br/>Crop and Environmental Analysis"]
    J --> M["Page 3<br/>State and District Analysis"]
    K --> N["Agricultural Insights"]
    L --> N
    M --> N

    style A fill:#DFF2E1,stroke:#21864A,color:#14532D
    style B fill:#E8F1FA,stroke:#318CE7,color:#123B65
    style D fill:#DCEBFA,stroke:#318CE7,color:#123B65
    style E fill:#DCEBFA,stroke:#318CE7,color:#123B65
    style J fill:#FFF0D6,stroke:#F39C12,color:#704000
    style N fill:#E5F1E8,stroke:#21864A,color:#14532D
```

### Workflow Explanation

1. **Dataset Collection:** Start with the agricultural dataset in CSV format.
2. **Data Inspection:** Examine the dataset structure, columns, and data quality.
3. **Data Preparation:** Prepare the dataset for database storage and reporting.
4. **MySQL Database:** Store the dataset and perform SQL-based cleaning and analysis.
5. **Power Query:** Transform and prepare data in Power BI.
6. **Data Validation:** Check the prepared data before analysis.
7. **Exploratory Data Analysis:** Analyze production, yield, rainfall, soil, and seasonal patterns.
8. **Dashboard Development:** Build three interactive Power BI dashboard pages.
9. **Agricultural Insights:** Present findings through visual reports.

---

## 🖥️ 3. Power BI Dashboard Preview

The project includes three interactive dashboard pages developed using Microsoft Power BI. These dashboards provide insights into agricultural production, crop yield, environmental factors, and geographical performance.

### 📊 Dashboard 1 – Agriculture Overview

This dashboard provides an overall summary of agricultural production, including total production, average crop yield, total farm area, and total records.

**Key Visualizations:**
- Total Production
- Average Crop Yield
- Total Farm Area
- Total Records
- Crop-wise Production
- Season-wise Production
- Yearly Production Trend
- State-wise Production Map

![Agriculture Overview Dashboard](Screenshots/Dashboard_Page1.png)

### 🌱 Dashboard 2 – Crop & Environmental Analysis

This dashboard analyzes the relationship between crop yield, rainfall, soil types, and agricultural seasons.

**Key Visualizations:**
- Rainfall vs Crop Yield
- Soil-wise Production
- Average Yield by Crop
- Season-wise Production

![Crop and Environmental Analysis Dashboard](Screenshots/Dashboard_Page2.png)

### 📍 Dashboard 3 – State & District Analysis

This dashboard compares crop production and average crop yield across different states and districts.

**Key Visualizations:**
- State-wise Crop Production
- Top 10 Districts by Production
- Average Crop Yield by State
- Crop Production by State

![State and District Analysis Dashboard](Screenshots/Dashboard_Page3.png)

**Dashboard Technology:** Microsoft Power BI

**Report Format:** `.pbix`

---

## 🎯 4. Project Objectives

- Analyze agricultural crop production across different Indian states and districts.
- Identify crop-wise production patterns.
- Analyze yearly crop production trends.
- Understand seasonal variations in agricultural production.
- Study the relationship between rainfall and crop yield.
- Analyze soil characteristics and their relationship with crop production.
- Identify top-performing states and districts.
- Develop interactive dashboards using Power BI.
- Perform data cleaning and SQL-based analysis using MySQL.

---

## 🛠️ 5. Technologies Used

| Technology | Purpose |
|---|---|
| MySQL | Data storage and SQL analysis |
| Microsoft Power BI | Interactive dashboard development |
| SQL | Data cleaning and querying |
| Microsoft Excel | Dataset inspection and preparation |
| CSV | Dataset storage and transfer |

---

## 📊 6. Dataset Description

The project uses an agricultural dataset containing 11 columns related to crop production, geographical information, weather conditions, and soil characteristics.

### Dataset Columns

| Column Name | Description |
|---|---|
| State_Name | Name of the Indian state |
| District_Name | Name of the district |
| Crop_Year | Agricultural production year |
| Season | Agricultural season |
| Crop | Name of the crop |
| Area | Land area used for cultivation |
| Production | Total crop production |
| annual_rainfall | Annual rainfall measurement |
| yeild | Crop yield measurement |
| Soil Type | Type of agricultural soil |
| Soil pH | Soil acidity or alkalinity measurement |

**Dataset format:** CSV

**Dataset filename:** `yeild_dataset.csv`

---

## 🧹 7. Data Cleaning and Preparation

Data preparation is an important stage of this project because raw datasets may contain missing values, duplicate records, inconsistent text values, and incorrect data formats.

The following cleaning activities are included in the project workflow:

- Check for missing and NULL values.
- Identify duplicate records.
- Remove unnecessary spaces from text columns.
- Standardize state, district, crop, and season names.
- Identify invalid numeric values.
- Verify column data types.
- Validate the cleaned dataset before visualization.

**Tools:** MySQL and Power Query in Power BI.

---

## 🗄️ 8. MySQL – Database Management and Analysis

MySQL is used to store and analyze the agricultural dataset.

### Database Details

- Database Name: `Crop_Yield_Project`
- Table Name: `yeild_dataset`
- Dataset Format: CSV

### SQL Operations

The following SQL operations are included in the project workflow:

1. Database creation.
2. Table creation.
3. Dataset import.
4. Missing-value identification.
5. Duplicate-record identification.
6. Data cleaning and standardization.
7. Aggregate calculations.
8. Crop-wise production analysis.
9. State-wise and district-wise production analysis.
10. Rainfall and crop yield analysis.

---

## 📈 9. Power BI Dashboard Development

An interactive Power BI report is developed with three dashboard pages.

### Page 1 – Agriculture Overview

**Purpose:** Provides an overall summary of agricultural production.

**Visualizations:**
- Total Production KPI
- Average Crop Yield KPI
- Total Farm Area KPI
- Total Records KPI
- Crop-wise Production
- Yearly Production Trend
- Season-wise Production
- State-wise Production Map

**Slicers:**
- Crop
- State_Name
- Crop_Year
- Season

### Page 2 – Crop & Environmental Analysis

**Purpose:** Examines crop production and environmental factors.

**Visualizations:**
- Rainfall vs Crop Yield Scatter Chart
- Season-wise Production
- Average Yield by Crop
- Soil-wise Production

**Slicers:**
- Crop
- Crop_Year

### Page 3 – State & District Analysis

**Purpose:** Compares agricultural performance across geographical regions.

**Visualizations:**
- State-wise Crop Production
- Top 10 Districts by Production
- Crop Production by State
- Average Crop Yield by State

**Slicers:**
- State_Name
- Crop_Year

---

## 🔍 10. Key Analysis Questions

This project aims to answer the following questions:

1. Which crops have the highest production?
2. Which states contribute the most to total agricultural production?
3. Which districts have the highest crop production?
4. How does crop production change over different years?
5. Which agricultural season contributes the most production?
6. How does annual rainfall relate to crop yield?
7. How does average crop yield vary across different crops?
8. How does production differ across soil types?
9. Which states have higher average crop yields?
10. What patterns can be identified in agricultural production?

---

## 📂 11. Project Folder Structure

```text
Crop-Yield-Prediction-Data-Analytics/
│
├── Dataset/
│   └── yeild_dataset.csv
│
├── PowerBI/
│   └── Crop_Yield_Prediction_Dashboard.pbix
│
├── SQL/
│   └── crop_yield_queries.sql
│
├── Screenshots/
│   ├── Dashboard_Page1.png
│   ├── Dashboard_Page2.png
│   └── Dashboard_Page3.png
│
└── README.md
```

---

## ⚙️ 12. How to Access the Project

### Requirements

- MySQL Workbench
- Microsoft Power BI Desktop
- Microsoft Excel (optional)

### Steps

1. Clone or download this GitHub repository.
2. Download the agricultural CSV dataset.
3. Create the database in MySQL.
4. Import the dataset into the MySQL table.
5. Execute the SQL queries provided in the SQL folder.
6. Open the Power BI `.pbix` file.
7. If necessary, update the data source connection.
8. Refresh the report to view the dashboards.

---

## 🚀 13. Future Enhancements

- Develop machine learning models for crop yield prediction.
- Compare different machine learning algorithms.
- Improve prediction accuracy through feature engineering.
- Incorporate additional weather and soil-related information.
- Build predictive analytics dashboards.
- Explore recommendations for agricultural planning.

---

## 🎓 14. Learning Outcomes

Through this project, the following skills are demonstrated:

- Data cleaning and preparation.
- MySQL database management.
- SQL querying and aggregation.
- Exploratory data analysis.
- Power BI dashboard development.
- Data visualization.
- Analytical thinking and interpretation.

---

## 👩‍💻 15. Author

**PRIYA M**

**Project:** Crop Yield Prediction Using Data Analytics

**Technologies:** MySQL | Power BI | SQL | Excel

**GitHub:** [Priya M](https://github.com/Priyam1518)

---

⭐ If you find this project useful, feel free to explore the repository.
