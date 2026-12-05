# Automobile Analytics Project

## Project Overview
This project focuses on analyzing automobile data using Microsoft Power BI. The dataset contains automobile specifications, engine details, fuel efficiency, and vehicle prices.

## Tools and Technologies
- Microsoft Power BI
- Power Query Editor
- DAX
- CSV Dataset

## Dataset Details
- Dataset: `Automobile_data.csv`
- Records: 205
- Columns: 26

## Work Completed

### 1. Data Cleaning and Transformation
- Imported the automobile dataset into Power BI.
- Renamed the query to `Automobile_Clean`.
- Replaced question marks (`?`) with null values.
- Changed columns to appropriate data types.
- Handled missing values using median and mode.

### 2. Missing Value Treatment

| Column | Treatment |
|---|---|
| normalized-losses | Median – 115 |
| num-of-doors | Mode – four |
| bore | Median – 3.31 |
| stroke | Median – 3.29 |
| horsepower | Median – 95 |
| peak-rpm | Median – 5200 |
| price | Kept null |

### 3. Calculated Columns
Created six calculated columns using DAX:

1. Power-to-Weight Ratio
2. Engine Size Category
3. Fuel Efficiency Category
4. Vehicle Volume
5. Cylinder Count
6. Engine Size per Cylinder

### 4. DAX Measures
Created five measures:

1. Avg Price
2. Avg Horsepower
3. Avg Engine Size
4. Avg Highway MPG
5. Total Vehicles

### 5. Data Model
- Checked the calculated columns and measures.
- Saved the Power BI project as `Automobile_Analytics.pbix`.

## Work Pending

The following dashboard development tasks are yet to be completed:

- Create KPI cards.
- Create a scatter chart.
- Create a matrix.
- Add slicers.
- Create additional charts.
- Create a Vehicle Tooltip report page.
- Test dashboard interactions.

## Conclusion
The data cleaning, transformation, calculated columns, and DAX measure creation stages have been completed. The next stage is to develop an interactive Automobile Analytics Dashboard using Power BI.
