# Netflix Content Overview Dashboard

## 📖 Table of Contents
- [Project Overview](#project-overview)
- [Business Problem](#business-problem)
- [Dataset Description](#dataset-description)
- [Data Cleaning / Preparation](#data-cleaning--preparation)
- [Exploratory Data Analysis (EDA)](#exploratory-data-analysis-eda)
- [Data Analysis](#data-analysis)
- [Key Insights](#key-insights)
- [Dashboard Overview](#dashboard-overview)
- [Tools & Technologies](#tools--technologies)
- [Dashboard Preview](#dashboard-preview)
- [Recommendations](#recommendations)
- [Limitations](#limitations)
- [Author](#author)

---

## Project Overview
This project analyzes Netflix content data using **Excel (Power Query)** and **PostgreSQL (SQL)** to explore trends in movies, TV shows, countries, genres, and content growth over time. The main focus was cleaning a messy real-world dataset and transforming it into a structure suitable for SQL analysis and dashboard visualization.

---

## Business Problem
Netflix content analysts need to understand:
- The distribution of movies vs TV shows
- Which countries produce the most content
- Cast and director patterns across content types
- Growth trends of Netflix content over the years
- Genre representation across the platform

This project provides insights using cleaned data, SQL queries, and a dashboard for easy interpretation.

---

## Dataset Description
The dataset is sourced from Kaggle: [Netflix Movies and TV Shows (Kaggle)](https://www.kaggle.com/datasets/shivamb/netflix-shows)  
Key columns include:
- `show_id`, `type`, `title`
- `director_count`, `cast_count`
- `country`, `date_added`, `release_year`, `rating`
- `duration_value`, `genre_1`, `genre_2`, `genre_3`

> **Note:** The dataset was cleaned and transformed before analysis.

---

## Data Cleaning / Preparation
Data cleaning was performed using **Excel Power Query**.  
Key steps included:
- Removing unnecessary columns (full cast/director lists)
- Standardizing missing values (`N/A`, `unknown`)
- Fixing column alignment and misformatted text
- Converting cast and director lists into numeric counts
- Ensuring correct data types for SQL analysis

The cleaned dataset is saved and used for SQL querying and dashboard building.

---

## Exploratory Data Analysis (EDA)
EDA focused on understanding content patterns and trends:
- Split between Movies and TV Shows
- Top countries by number of titles
- Cast and director size patterns
- Growth of content over time
- Genre distribution

---

## Data Analysis
SQL and Excel were used to analyze the cleaned dataset:
- Aggregations and groupings to answer EDA questions
- Growth trend calculations
- Genre and country comparisons
- Cast and director size comparisons

SQL queries can be viewed here: [SQL Queries Screenshot](https://github.com/Solomon-Sandra/Netflix_overview_dashboard/blob/main/Netflix_sql.png)

---

## Key Insights
- **Movies dominate Netflix content** (~70% Movies vs 30% TV Shows)  
- **United States produces the most titles**  
- **TV Shows generally have larger casts than Movies**  
- Netflix content has grown steadily over the years  
- Popular genres include **Dramas** and **Comedy**

---

## Dashboard Overview
An interactive dark-themed Excel dashboard was created, featuring:
- KPI cards (Total Titles, Movies %, TV Shows %, Top Country)
- Charts showing distribution by Type, Country, and Genre
- Growth trends over years
- Average cast and director counts
- Interactive slicers for filtering by Type, Year Added, and Country

---

## Tools & Technologies
- **Excel**
  - Power Query
  - Pivot Tables
  - Charts & Slicers
- **PostgreSQL**
  - SQL querying and analysis

---

## Dashboard Preview
- **Cleaned Dataset:** [View](https://github.com/Solomon-Sandra/Netflix_overview_dashboard/blob/main/netflix_clean.png)  
- **Charts & Tables:** [View](https://github.com/Solomon-Sandra/Netflix_overview_dashboard/blob/main/netflix_analysis.png)  
- **SQL Queries Screenshot:** [View](https://github.com/Solomon-Sandra/Netflix_overview_dashboard/blob/main/Netflix_sql.png)
<img width="917" height="374" alt="netflix_dashboard" src="https://github.com/user-attachments/assets/8f013467-6ee7-4dac-b33a-ffc02c15a7de" />

---

## Recommendations
- Focus analysis on **countries producing the most content** for market expansion insights  
- Explore **cast and director patterns** to understand production differences between Movies and TV Shows  
- Monitor **content growth trends** for forecasting and planning new releases  
- Highlight **dominant genres** for targeted recommendations or partnerships  

---

## Limitations
- The dataset is not up to date; the latest entries are from 2021.  
- Some countries and genres have missing values, affecting the completeness of insights.  

---

## Author
**Sandra Solomon**


