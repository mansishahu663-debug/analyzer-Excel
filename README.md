# PR. 2 Analyzer - Sales and Profit Analytics Project

## 1. Introduction
This project is an advanced data analysis and visualization exercise, utilizing Microsoft Excel's powerful tools to derive insights from a sales dataset. The primary objective is to transform raw transactional data into meaningful business intelligence, culminating in a comprehensive and interactive dashboard.

The analysis covers core areas of business performance, including customer segmentation, regional sales, product performance, and forecasting using statistical modeling.

## 2. Project Methodology: How the Work is Done

The project was executed through a series of advanced Excel techniques and data manipulation steps:

| Task | Category | Description |
| :--- | :--- | :--- |
| **Data Preparation** | Formulas & Formatting | Creation of a `Timestamp` column (`NOW()`) and application of **Conditional Formatting** to highlight the Top 10 highest-value customers based on their **Total Purchase**. |
| **Descriptive Analytics** | Data Analysis Toolpak | Used **Descriptive Statistics** to calculate Mean, Median, Mode, Standard Deviation, and other metrics for the 'Sales' column, providing the foundational KPIs. |
| **Statistical Modeling** | Data Analysis Toolpak | Performed **Linear Regression** on the relationship between **Profit** and **Sales** to determine correlation and predictive power (as evidenced by the $R^2$ value of $\approx 0.598$). |
| **Dynamic Analysis** | Formulas & Controls | Implemented a **WHAT IF Analysis** feature to dynamically calculate the impact of changing the 'Discount Rate' on the overall **Total Profit**. |
| **Advanced Data Handling** | Formulas & Filtering | Identified **High-Value Customers** using a combination of `INDEX()`, `MATCH()`, and filtering techniques. |
| **Visual Formatting** | Custom Formatting | Added custom formatting with **Up/Down Arrows** to indicate monthly sales growth/decline in the Pivot Table data. |
| **Data Aggregation** | Pivot Tables | Created multiple Pivot Tables to slice the data by **Region**, **Product Category**, and **Date (Monthly)** for visualization purposes. |

## 3. Core Information and Key Insights Inside the Project

The Excel file (`PR. 2 Analyzer.xlsx`) contains several sheets, each dedicated to a specific part of the analysis.

### Analytical Outputs:

* **Descriptive Statistics:** Confirms the central tendency, variability, and shape of the Sales distribution.
* **Regression Analysis:**
    * **$R^2$ Value:** $\approx 0.598$ (59.8%), indicating that **Sales** is a reasonably strong predictor of **Profit**. This suggests a good linear relationship.
    * **Coefficients:** Provides the formula to predict profit based on sales volume.
* **Pivot Table Outputs:** Supplies the summarized data for the three main charts, revealing:
    * **Regional Performance:** The **West** and **Central** regions drive the highest revenue.
    * **Product Performance:** **Books** and **Electronics** are the top-selling categories.

### Interactivity:

* **WHAT IF Analysis:** The workbook allows users to input a hypothetical discount rate and immediately observe the resulting change in the **Dynamic Profit**.

## 4. Dashboard Description (Data Storytelling)

The final sheet, **'Dashboard'**, serves as the single-page summary of all analyses.  It is designed for maximum clarity, efficiency, and user interaction.

### Dashboard Layout & Features:

| Section | Content | Purpose |
| :--- | :--- | :--- |
| **Header & Controls** | Title, **Region Slicer**, **Product Slicer** | Allows real-time filtering of all visualizations. |
| **Key Performance Indicators (KPIs)** | Total Revenue, Average Sale Value | Provides an immediate high-level snapshot of overall performance. |
| **Visualizations (Charts)** | **Line Chart** (Monthly Sales Trend), **Bar Chart** (Sales by Region), **Pie Chart** (Sales by Product Category) | Visualizes seasonality, geographical distribution, and product mix. |

The dashboard structure prioritizes KPIs at the top, followed by trends and distributions, making it a powerful tool for quick and informed decision-making.
