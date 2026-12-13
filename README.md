
# Employee Attrition & Workforce Analytics

## Project Overview

An end-to-end workforce analytics project aimed at identifying employee attrition patterns, understanding high-risk workforce segments, and developing data-driven employee retention strategies.

## Live Interactive Dashboard

[View Tableau Dashboard](https://public.tableau.com/views/EmployeeAttritionWorkforceAnalytics_17971415973930/WorkforceAnalytics)

## Tools & Technologies

- Python: Pandas, NumPy, Matplotlib
- SQL: Aggregations, CTEs, Window Functions
- Tableau: Interactive Dashboard and KPI Reporting
- Google Colab: Data Analysis
- GitHub: Project Documentation

## Business Objectives

- Identify workforce segments with high attrition rates.
- Evaluate the relationship between salary, satisfaction, workload and employee retention.
- Identify non-linear patterns in employee behaviour.
- Develop actionable workforce retention recommendations.

## Dataset Overview

| Metric | Value |
|---|---:|
| Total Records | 14,999 |
| Employees Left | 3,571 |
| Employees Retained | 11,428 |
| Overall Attrition Rate | 23.81% |
| Departments | 10 |
| Missing Values | 0 |
| Duplicate Rows | 3,008 |

## Project Methodology

1. Data Cleaning and Validation
2. Exploratory Data Analysis
3. Feature Engineering
4. SQL-Based Business Analysis
5. Multivariate Workforce Segmentation
6. Duplicate Sensitivity Analysis
7. Interactive Tableau Dashboard
8. Business Recommendations

## Key Analytical Findings

- HR recorded the highest departmental attrition rate of 29.09%, compared to 14.44% in Management.
- Low-salary employees recorded 29.69% attrition, compared to 6.63% among high-salary employees.
- Employees with low satisfaction demonstrated approximately 55% attrition.
- Employees combining low salary, low satisfaction and high workload recorded 73.83% attrition.
- Project allocation demonstrated a U-shaped relationship with attrition, indicating potential risks associated with both underutilisation and excessive workload.
- Employee attrition peaked at five years of tenure.

## Sensitivity Analysis

Duplicate records were examined to evaluate their influence on analytical findings.

Removing duplicate rows reduced the dataset from 14,999 to 11,991 records and decreased the observed attrition rate from approximately 23.81% to 16.60%.

Although absolute attrition rates changed, important patterns, including the five-year tenure peak, remained visible.

The original dataset was retained for the primary dashboard because unique employee identifiers were unavailable to establish whether identical records represented duplicate employees.

## Business Recommendations

- Prioritise retention initiatives for low-satisfaction employee segments.
- Review compensation competitiveness across salary groups.
- Balance project allocation to reduce underutilisation and excessive workload.
- Introduce career development interventions around four to five years of tenure.
- Conduct targeted employee feedback sessions in high-attrition departments.

## Dashboard Features

- Workforce KPI Summary
- Department-wise Attrition
- Salary-wise Attrition
- Satisfaction Analysis
- Workload Analysis
- Project Allocation Analysis
- Tenure Analysis

## Limitations

- Absence of unique employee identifiers.
- Potential influence of duplicate records.
- Observed relationships represent associations rather than proven causation.
- Findings are specific to the available dataset.

## Conclusion

This project demonstrates how Python, SQL and Tableau can transform workforce data into actionable business insights through exploratory analysis, segmentation, sensitivity testing and interactive visualisation.
