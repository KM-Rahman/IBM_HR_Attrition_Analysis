# IBM HR Attrition Analysis

A Power BI dashboard exploring employee attrition, workforce composition, departmental patterns, age groups, gender, job satisfaction and educational backgrounds.

## Dashboard Preview

![IBM HR Attrition Analysis Dashboard](screenshots/hr-attrition-dashboard.png)

## Project Overview

The IBM HR Attrition Analysis dashboard provides an interactive overview of workforce composition and employee attrition. It brings together key workforce indicators and several demographic and organizational breakdowns to support exploration of attrition patterns.

## Dashboard Highlights

| KPI | Value |
|---|---:|
| Overall Employees | 1,470 |
| Attrition | 237 |
| Attrition Rate | 16.12% |
| Active Employees | 1,233 |
| Average Age | 37 |

The dashboard includes:

- Department-wise attrition
- Employee distribution by age group and gender
- Job satisfaction ratings by job role
- Education field-wise attrition
- Attrition by gender across age groups
- Education-level filter buttons

## Key Observations

- The dashboard reports an attrition rate of **16.12%** (237 out of 1,470 employees).
- Research & Development accounts for **133** attrition records (56.12% of the displayed total), followed by Sales with 92 and Human Resources with 12.
- The **25–34** age group is the largest age-group attrition segment, with 112 records.
- The gender breakdown shown across the age-group charts totals 150 male and 87 female attrition records.
- The dashboard provides a job-role satisfaction matrix and education field-wise attrition visualization.

These are descriptive observations from the dashboard. They do not, by themselves, establish causes of attrition or demographic-specific attrition rates.

## DAX Measures

### Active Employees

```dax
Active Employees =
SUM('WA_Fn-UseC_-HR-Employee-Attriti'[EmployeeCount])
-
SUM('WA_Fn-UseC_-HR-Employee-Attriti'[Attrition Count])
```

### Attrition Rate

```dax
Attrition Rate =
SUM('WA_Fn-UseC_-HR-Employee-Attriti'[Attrition Count])
/
SUM('WA_Fn-UseC_-HR-Employee-Attriti'[EmployeeCount])
```

## Data Model

The supplied Power BI model screenshot shows a single primary dataset table.

![Data Model](screenshots/hr-attrition-model.png)

## Source and Data View

The following screenshots document the visible dataset fields and data view in Power BI.

### Data View

![Power BI Data View](screenshots/hr-attrition-data-view.png)

### Data Fields — 1

![Data Fields 1](screenshots/hr-attrition-fields-1.png)

### Data Fields — 2

![Data Fields 2](screenshots/hr-attrition-fields-2.png)

## Technology Stack

- **Microsoft Power BI** — dashboard development, model presentation and visualization
- **DAX** — KPI calculations and measures

## Repository Structure

```text
IBM_HR_Attrition_Analysis/
├── dashboard/
│   └── IBM HR Attrition Dashboard.pbix
├── documentation/
│   └── IBM_HR_Attrition_Analysis_Case_Study.pdf
├── screenshots/
│   ├── hr-attrition-dashboard.png
│   ├── hr-attrition-data-view.png
│   ├── hr-attrition-fields-1.png
│   ├── hr-attrition-fields-2.png
│   └── hr-attrition-model.png
└── README.md
```

## Case Study Report

A detailed PDF case study accompanies this dashboard:

[**IBM HR Attrition Analysis Case Study (PDF)**](documentation/IBM_HR_Attrition_Analysis_Case_Study.pdf)

## Note

This repository documents a dashboard analysis. Interpretations are descriptive and should not be treated as evidence of causation. Review the dashboard file and any data it contains for privacy and sharing considerations before redistributing.

## Author

**Kazi Mahfujur Rahman**
