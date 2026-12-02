
# MTA Daily Ridership Analysis & Forecasting

## 1. Project Overview

This project analyzes daily ridership and traffic data from the Metropolitan Transportation Authority (MTA) to understand transportation trends and recovery patterns following the COVID-19 disruption.

The project examines daily activity across multiple MTA transportation services, compares ridership with comparable pre-pandemic levels, identifies important patterns, and develops a short-term subway ridership forecast.

**Project Period:** March 1, 2020 – October 31, 2024

## 2. Project Objectives

- Clean and preprocess the original dataset.
- Analyze daily and monthly ridership trends.
- Compare transportation services.
- Measure recovery against pre-pandemic activity.
- Identify weekday, weekend, and seasonal patterns.
- Detect unusual ridership observations.
- Forecast subway ridership for the upcoming period.
- Build interactive dashboards using business intelligence tools.
- Present analytical findings and business recommendations.

## 3. Team Members

| Name | Role |
|---|---|
| Ziad Emad | Team Leader |
| Amr Mohsen | Team Member |
| Abdullah Safwat | Team Member |
| Gerges Nagih | Team Member |
| Nourhan Sayed | Team Member |

## 4. Team Responsibilities

| Responsibility | Student |
|---|---|
| Data Cleaning | Amr Mohsen |
| Excel Dashboard | Gerges Nagih |
| Power BI Modeling and DAX | Ziad Emad |
| Power BI Visualization / Prediction | Ziad Emad and Nourhan Sayed |
| Tableau Dashboard | Abdullah Safwat |
| SQL | Amr Mohsen |
| Python | Nourhan Sayed |
| Business Questions | Abdullah Safwat |
| PowerPoint Presentation | Ziad Emad |

## 5. Instructor

**Fatimah Farouk**

## 6. Tools & Technologies

- **Python:** Data cleaning, preprocessing, analysis, and forecasting.
- **Google Colab:** Running Python notebooks.
- **Pandas:** Data manipulation and preparation.
- **NumPy:** Numerical calculations.
- **Matplotlib:** Data visualization.
- **Seaborn:** Statistical visualization.
- **SciPy:** Statistical testing.
- **SQL / SQLite:** Database management and analytical queries.
- **Microsoft Excel:** Data preparation, analysis, and dashboards.
- **Power BI:** Interactive dashboards and data modeling.
- **Power Query:** Data transformation.
- **DAX:** Measures and calculations.
- **Tableau:** Data visualization and dashboards.
- **GitHub:** Project collaboration and version control.

## 7. Dataset Overview

The primary dataset used in this project is `MTA_Daily_Ridership.csv`.

| Attribute | Details |
|---|---|
| Dataset Name | MTA Daily Ridership |
| Data Source | Metropolitan Transportation Authority (MTA) |
| Date Range | March 1, 2020 – October 31, 2024 |
| Total Records | 1,706 |
| Original Columns | 15 |
| Prepared Columns | 19 |
| Data Frequency | Daily |
| Main Indicators | 7 |

### Transportation Services

The dataset contains daily activity measures for:

1. Subways
2. Buses
3. Long Island Rail Road (LIRR)
4. Metro-North Railroad
5. Access-A-Ride
6. Bridges and Tunnels
7. Staten Island Railway

The dataset also includes percentages representing activity compared with comparable pre-pandemic days.

## 8. Key Performance Indicators (KPIs)

### 8.1 Dataset Quality KPIs

The following figures are based on the supplied dataset and cleaned project files.

- **Total Records:** 1,706
- **Original Columns:** 15
- **Prepared Columns:** 19
- **Transportation Indicators:** 7
- **Missing Values:** 0
- **Duplicate Rows:** 0
- **Duplicate Dates:** 0
- **Invalid Dates:** 0
- **Missing Calendar Dates:** 0
- **Negative Numeric Values:** 0
- **Zero-Valued Numeric Cells:** 86
- **Records Flagged for Review:** 54
- **Staten Island Railway Ridership Zero Values:** 32

### 8.2 Recent Year-over-Year Performance

Comparison between November 2023–October 2024 and November 2022–October 2023.

| Transportation Service | Change |
|---|---:|
| Subway Ridership | +3.7% |
| Bus Ridership | -6.8% |
| LIRR Ridership | +17.0% |
| Metro-North Ridership | +14.2% |
| Access-A-Ride Scheduled Trips | +20.5% |
| Bridges & Tunnels Traffic | +0.6% |

### 8.3 Recovery KPIs

Average percentage of comparable pre-pandemic-day activity during June 2022–October 2024.

| Transportation Service | Average Recovery |
|---|---:|
| Subways | 68.9% |
| Buses | 62.5% |
| LIRR | 78.4% |
| Metro-North | 71.0% |
| Bridges & Tunnels | 100.5% |

These values represent average recovery during the specified period, not current-day recovery.

### 8.4 Forecasting KPI

- **Forecast Target:** Subway Ridership
- **Forecast Horizon:** 60 Days
- **Model:** Log-linear time trend with weekday indicator variables
- **Testing Period:** 60 Days
- **Mean Absolute Percentage Error (MAPE):** 10.1%

## 9. Project Workflow

| Phase | Task |
|---|---|
| 1. Data Collection | Load the original MTA dataset and inspect its structure. |
| 2. Data Preparation | Clean, transform, and prepare the data using Python. |
| 3. Data Quality | Check missing values, duplicates, invalid dates, and unusual records. |
| 4. Data Modeling | Build structured tables and relationships for analysis. |
| 5. Data Analysis | Perform exploratory analysis, statistical analysis, and trend analysis. |
| 6. Forecasting | Develop and evaluate the subway ridership forecasting model. |
| 7. Dashboards | Build reporting and visualization deliverables using Excel, Power BI, and Tableau. |
| 8. Final Delivery | Prepare the final report, presentation, and project documentation. |

## 10. Data Cleaning & Preparation

The project includes the following data preparation activities:

- Loading the original CSV dataset.
- Inspecting dataset dimensions and column types.
- Converting the Date column into a proper date format.
- Sorting records chronologically.
- Standardizing column names.
- Checking missing and duplicate values.
- Validating numeric fields.
- Creating additional date-related attributes.
- Identifying unusual and zero-valued records.
- Preparing the cleaned dataset for analysis and visualization.

### Cleaned Workbook Structure

The cleaned Excel workbook contains:

- `Cleaned_Data`
- `Data_Quality_Report`
- `Review_Flags`
- `Transformation_Log`

## 11. Data Analysis & Methodology

The analytical process includes:

- Descriptive statistical analysis.
- Daily and monthly ridership trend analysis.
- Seven-day moving averages.
- Weekday and weekend comparisons.
- Holiday and near-holiday analysis.
- Monthly seasonality analysis.
- Pre-pandemic recovery comparisons.
- Subway anomaly detection.
- Statistical hypothesis testing.
- Short-term subway ridership forecasting.

### Statistical Methods

- Mean and Median
- Standard Deviation
- Coefficient of Variation
- Skewness
- Kruskal-Wallis Test
- Mann-Whitney Test
- Median Absolute Deviation (MAD)

## 12. Main Analytical Findings

The analysis identified several important findings:

- MTA transportation activity experienced a significant decline during the COVID-19 disruption.
- Recovery patterns differ across transportation services.
- Subway ridership increased by 3.7% in the latest 12-month comparison.
- Bus ridership decreased by 6.8% in the same comparison.
- LIRR ridership increased by 17.0%.
- Metro-North ridership increased by 14.2%.
- Access-A-Ride scheduled trips increased by 20.5%.
- Bridges & Tunnels traffic increased by 0.6%.
- Weekday and weekend ridership patterns show significant differences.
- The anomaly detection process identified 75 subway observations for further investigation.

## 13. Dashboards & Visualization

The project includes visualization and reporting deliverables developed using:

### Excel
- Data analysis.
- Pivot tables.
- Dashboard reporting.
- Performance comparisons.

### Power BI
- Data modeling.
- DAX calculations.
- Interactive dashboards.
- Ridership performance analysis.
- Forecasting visualization.

### Tableau
- Interactive data visualization.
- Ridership trend analysis.
- Transportation performance dashboards.

## 14. Project Deliverables

The final project includes:

1. Original MTA Daily Ridership Dataset.
2. Cleaned Excel Dataset.
3. Data Quality Report.
4. Python Analysis Notebook.
5. SQL Scripts.
6. Excel Dashboard.
7. Power BI Dashboard and Data Model.
8. Tableau Dashboard.
9. Executive PowerPoint Presentation.
10. Project Documentation.

## 15. Challenges & Limitations

During the analysis, several challenges and limitations were identified:

- Significant changes in ridership caused by the COVID-19 pandemic.
- Different recovery patterns across transportation services.
- Weekday, weekend, and holiday effects on daily ridership.
- Unusual observations requiring additional investigation.
- Zero-valued Staten Island Railway records requiring validation.
- Limited availability of route-level and station-level information.
- The dataset ends on October 31, 2024.
- The forecasting model does not include every external factor affecting transportation demand.

### Data Quality Note

The cleaned workbook identifies 54 records requiring review because the Staten Island Railway comparable pre-pandemic-day percentage equals zero. These values were retained rather than overwritten or imputed.

Further validation is recommended before using these records in operational recovery comparisons.

## 16. Future Improvements

Potential future improvements include:

- Adding more recent MTA ridership data.
- Incorporating weather and special-event information.
- Performing route-level and station-level analysis.
- Improving forecasting accuracy using additional explanatory variables.
- Developing more advanced time-series forecasting models.
- Enhancing dashboard interactivity.
- Automating data updates and reporting.
- Investigating unusual observations in greater detail.

## 17. Project Status

**In Progress**

The main data preparation, analysis, forecasting, dashboard development, and presentation deliverables are documented. Further validation of specific data-quality exceptions and final project review remain outstanding.

---

**MTA Daily Ridership Analysis & Forecasting Project**

*Turning Daily Transportation Data into Meaningful Business Insights.*
