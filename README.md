# Smart Bike-Sharing Analytics
### Multi-City Station Performance & Availability Dashboard

## Project Overview

This project focuses on analysing bike-sharing station performance and bike availability across multiple cities using Microsoft Power BI.

The dashboard provides insights into station distribution, docking capacity, bike occupancy, monthly and quarterly availability trends, and data quality. It helps understand how bike-sharing infrastructure is distributed and how station capacity is utilized across different cities.

## Project Objectives

- Analyse bike station distribution across cities.
- Compare total docking capacity between cities.
- Evaluate bike occupancy rates.
- Track monthly and quarterly bike availability trends.
- Assess the quality and reliability of availability records.
- Build an interactive, single-page Power BI dashboard.

## Tools & Technologies

- Microsoft Excel – Initial data exploration.
- Power Query – Data cleaning and transformation.
- Power BI – Data modelling, DAX calculations and dashboard development.
- DAX – KPI and analytical measure creation.

## Data Preparation & Transformation

The dataset was prepared using Power Query with the following steps:

- Created separate raw and staging queries.
- Removed duplicate records.
- Created a unique Station Key.
- Developed dimension tables for City, Station and Date.
- Created a fact table for bike availability observations.
- Added capacity validation checks.
- Classified records using Data Quality Status.
- Extracted date attributes such as Year, Month and Quarter.

## Data Model

The project follows a dimensional data modelling approach.

**Fact Table:**
- Fact_Bike_Usage

**Dimension Tables:**
- Dim_Station
- Dim_City
- Dim_Date

Relationships were established using Station Key, City and Date fields.

## Dashboard Preview

![Smart Bike-Sharing Analytics Dashboard](Dashboard.png)

## Key Performance Indicators (KPIs)

- Total Bike Stations
- Cities Covered
- Bike Occupancy Rate
- Total Bike Capacity

## Dashboard Analysis

The dashboard includes the following analytical visuals:

1. **Bike Stations by City** – Compares station distribution across cities.
2. **City-wise Station Capacity Ranking** – Analyses docking capacity across cities.
3. **Bike Occupancy Rate by City** – Compares capacity occupancy across cities.
4. **Monthly Bike Availability Trend** – Tracks monthly changes in average available bikes.
5. **Quarterly Bike Availability Trend** – Compares availability patterns across quarters and years.
6. **Data Quality Status Distribution** – Examines valid and inconsistent availability records.
7. **Station Status Distribution** – Analyses stations based on their recorded operational status.

## Data Quality Analysis

The dataset was classified into four categories:

| Data Quality Status | Records |
|---|---:|
| Valid | 1,571 |
| Capacity Mismatch | 1,091 |
| No Availability Data | 191 |
| Zero Capacity | 3 |
| **Total** | **2,856** |

Capacity mismatch records were retained for further investigation rather than being automatically corrected or deleted.

## Key Insights

- Lyon has the highest recorded bike station count, with 448 stations.
- Lyon has a total bike docking capacity of 9,350.
- JCDecauxBike records a bike occupancy rate of 73%.
- November records an average bike availability of 7 bikes.
- Q4 2025 records an average bike availability of 7.9 bikes.
- Data quality analysis identified capacity mismatches that require further investigation.

## Interactive Dashboard Features

The dashboard includes slicers for:

- City
- Year
- Station Status

These filters allow users to explore station performance and availability across different cities, years and station statuses.

## Business Value

This analysis can support bike-sharing operators in:

- Understanding station distribution across cities.
- Monitoring docking capacity utilization.
- Identifying periods of lower bike availability.
- Comparing availability trends over time.
- Identifying data quality issues requiring investigation.

## Project Limitations

- The dataset contains station-level availability observations, not individual customer trip records.
- Revenue, travel distance and operating cost information are not available.
- Bike occupancy is calculated using valid availability observations.
- Data quality mismatches may affect the interpretation of some metrics.

## Conclusion

The Smart Bike-Sharing Analytics project demonstrates how Power BI can transform raw bike-sharing station data into meaningful business insights through data preparation, dimensional modelling, DAX measures and interactive visualizations.

The dashboard provides a consolidated view of multi-city station performance, docking capacity, bike occupancy, availability trends and data quality.

---

**Project Type:** Data Analytics | Business Intelligence

**Developed Using:** Microsoft Power BI
