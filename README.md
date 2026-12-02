# MTA Daily Ridership Analysis & Forecasting

##Project Overview
This project analyzes daily ridership and traffic data from the Metropolitan Transportation Authority (MTA) to understand how transportation activity changed during and after the COVID-19 disruption.

It examines daily trends across multiple MTA services, compares activity with comparable pre-pandemic days, identifies calendar-related patterns and unusual observations, and develops a short-term subway ridership forecast.

The analysis covers 1 March 2020 to 31 October 2024.
##Project Objectives
- Clean and validate the daily ridership dataset.
- Analyze daily and monthly ridership trends across MTA services.
- Compare service activity with comparable pre-pandemic-day levels.
- Identify weekday, weekend, holiday, and seasonal patterns.
- Detect unusual subway ridership observations.
- Forecast short-term subway ridership.
- Present findings through Excel, Power BI, and Tableau dashboards.
##Team Members
- Ziad Emad — Team Leader
- Amr Mohsen
- Abdullah Safwat
- Gerges Nagih
- Nourhan Sayed
##Team Responsibilities
Responsibility	Student
Data Cleaning	Amr Mohsen
Excel Dashboard	Gerges Nagih
Power BI Modeling and DAX	Ziad Emad
Power BI Visualization / Prediction	Ziad Emad and Nourhan Sayed
Tableau Dashboard	Abdullah Safwat
SQL	Amr Mohsen
Python	Nourhan Sayed
Business Questions	Abdullah Safwat
PowerPoint Presentation	Ziad Emad

##Instructor
Fatimah Farouk
##Tools & Technologies
- Python / Google Colab — Data preparation, exploratory analysis, statistical analysis, visualizations, and forecasting.
- Pandas and NumPy — Data manipulation and numerical operations.
- Matplotlib and Seaborn — Data visualization.
- SciPy — Statistical testing.
- SQL / SQLite — Data loading, table creation, cleaning queries, and exploratory queries.
- Microsoft Excel — Cleaned dataset, quality report, review flags, and dashboards.
- Power BI — Data modeling and interactive dashboards.
- Power Query — Data transformation.
- DAX — Measures and calculations.
- Tableau — Data visualization and dashboards.
- GitHub — Project collaboration and version control.
##Dataset Overview
The primary source file is MTA_Daily_Ridership.csv.
Dataset Attribute	Details
Date Range	1 March 2020 – 31 October 2024
Number of Records	1,706
Original Columns	15
Prepared Columns	19
Observation Frequency	Daily
Main Indicators	7 transportation and traffic indicators

Transportation Indicators
The dataset contains daily activity measures for:
1. Subways
2. Buses
3. Long Island Rail Road (LIRR)
4. Metro-North Railroad
5. Access-A-Ride
6. Bridges and Tunnels
7. Staten Island Railway
Each indicator is accompanied by a percentage of comparable pre-pandemic-day activity.
Key Performance Indicators (KPIs)
Dataset & Data Quality KPIs
- Total daily records: 1,706
- Date coverage: 1 March 2020 – 31 October 2024
- Original dataset columns: 15
- Prepared dataset columns: 19
- Transportation indicators: 7
- Missing or null cells: 0
- Duplicate rows: 0
- Duplicate dates: 0
- Invalid dates: 0
- Missing calendar dates: 0
- Negative numeric cells: 0
- Zero-valued numeric cells: 86
- Rows flagged for review: 54
- Staten Island Railway ridership zero values: 32
- Staten Island Railway comparable pre-pandemic percentage equal to zero: 54 records
Data Quality Note: The 54 review records were flagged because the Staten Island Railway comparable pre-pandemic-day percentage is zero. These values were retained in the cleaned workbook and were not overwritten or imputed.

Recent Year-over-Year Activity KPIs
Comparison between November 2023–October 2024 and November 2022–October 2023:
Indicator	Change in Average Daily Activity
Subway Ridership	+3.7%
Bus Ridership	-6.8%
LIRR Ridership	+17.0%
Metro-North Ridership	+14.2%
Access-A-Ride Scheduled Trips	+20.5%
Bridges & Tunnels Traffic	+0.6%

Recovery KPIs
Average percentage of comparable pre-pandemic-day activity during June 2022–October 2024:
Indicator	Average Recovery
Subways	68.9%
Buses	62.5%
LIRR	78.4%
Metro-North	71.0%
Bridges & Tunnels	100.5%

These figures represent phase averages, not current-day recovery values.
Forecasting KPI
- Forecast Target: Subway Ridership
- Forecast Horizon: 60 Days
- Model Approach: Log-linear time trend with weekday indicator variables
- Hold-out Evaluation Period: 60 Days
- Reported MAPE: 10.1%
Project Workflow
Phase	Task
1. Data Collection & Loading	Load the original MTA daily ridership CSV and inspect its structure and date coverage.
2. Data Preparation	Parse dates, standardize field names, retain numeric measures, and prepare the cleaned dataset.
3. Data Quality & Validation	Check missing values, negative values, duplicates, date continuity, and unusual records.
4. Data Modeling & SQL	Create and query structured SQL tables.
5. Exploratory & Statistical Analysis	Analyze daily trends, moving averages, weekday patterns, seasonality, and recovery percentages.
6. Forecasting	Develop and evaluate the short-term subway ridership forecast.
7. Dashboards & Visualization	Prepare dashboards using Excel, Power BI, and Tableau.
8. Review & Delivery	Review findings and prepare the final report and presentation.

Data Preparation & Quality Checks
The cleaned workbook contains four main sheets:
- Cleaned_Data
- Data_Quality_Report
- Review_Flags
- Transformation_Log
Documented preparation steps include:
- Converting the Date field into a date format.
- Sorting records chronologically.
- Standardizing column names.
- Retaining numeric measures as integer fields.
- Adding Year, Month, and Day attributes.
- Adding a Quality_Status field.
- Creating a review register for records requiring additional investigation.
- Retaining all original source rows.
Analysis & Methodology
The project includes:
- Descriptive statistical analysis.
- Daily and monthly trend analysis.
- 7-day moving averages.
- Weekday and weekend comparisons.
- Holiday and near-holiday analysis.
- Monthly seasonality analysis.
- Recovery analysis using comparable pre-pandemic-day percentages.
- Subway anomaly detection using a rolling median baseline and robust MAD scaling.
- Kruskal-Wallis statistical testing.
- Mann-Whitney statistical testing.
- Short-term subway ridership forecasting.
Main Findings
- The COVID-19 disruption caused a significant reduction in daily MTA activity.
- Recovery patterns differ across transportation services.
- LIRR and Metro-North showed strong increases in the latest 12-month comparison.
- Access-A-Ride scheduled trips increased by 20.5%.
- Bus average daily activity declined by 6.8%.
- Subway average daily activity increased by 3.7%.
- Weekday and weekend ridership patterns differ significantly.
- The anomaly review identified 75 subway observations for investigation.
Project Deliverables
- Original MTA Daily Ridership Dataset.
- Cleaned Excel Dataset.
- Data Quality Report.
- Python Analysis Notebook.
- SQL Scripts.
- Excel Dashboard.
- Power BI Dashboard and Data Model.
- Tableau Dashboard.
- Executive PowerPoint Presentation (34 Slides).
Limitations & Future Improvements
- The dataset ends on 31 October 2024.
- The analysis uses daily aggregated data rather than passenger-level or station-level information.
- Additional route-level and station-level data could improve the analysis.
- More detailed weather and special-event data could improve anomaly detection.
- The Staten Island Railway zero-value records require further validation.
- Future forecasting could incorporate additional external variables and more advanced time-series models.
Project Status

The main data preparation, analysis, forecasting, dashboard, and presentation work has been documented. Further validation of specific data-quality exceptions and final project review remain outstanding.
In Progress
