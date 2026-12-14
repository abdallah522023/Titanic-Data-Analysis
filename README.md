# Titanic Data Analysis

An end-to-end data analysis project exploring passenger demographics, travel characteristics, and survival patterns in the Titanic dataset. The project combines data cleaning in **Power Query**, a **Power BI** semantic model, and two formula-driven **Excel dashboards**.

## Project Objectives

- Clean missing values while preserving all passenger records.
- Explore survival patterns by sex, ticket class, age group, and embarkation port.
- Analyze passenger demographics, ticket fares, and travel groups.
- Present findings through clear dashboards and key performance indicators (KPIs).

## Tools & Technologies

- **Microsoft Excel:** Tables, formulas, charts, and dashboard design.
- **Power Query (M):** Data preparation, type conversion, and missing-value treatment.
- **Power BI:** Semantic modeling and DAX measures.
- **CSV:** Raw and cleaned data.

## Dataset

The supplied Titanic dataset contains **891 passenger records and 12 columns**.

| Column | Description |
| --- | --- |
| PassengerId | Unique passenger identifier |
| Survived | Survival status (0 = No, 1 = Yes) |
| Pclass | Ticket class (1st, 2nd, or 3rd) |
| Name | Passenger name |
| Sex | Passenger gender |
| Age | Passenger age in years |
| SibSp | Number of siblings or spouses aboard |
| Parch | Number of parents or children aboard |
| Ticket | Ticket number |
| Fare | Passenger fare in pounds sterling |
| Cabin | Cabin identifier |
| Embarked | Embarkation port (S = Southampton, C = Cherbourg, Q = Queenstown) |

## Data Cleaning with Power Query

The cleaning workflow reads the source CSV, promotes headers, converts blank values to null, assigns appropriate data types, and handles missing values.

| Column | Missing Before | Replacement Method | Missing After |
| --- | ---: | --- | ---: |
| Age | 177 | Median age (28) | 0 |
| Cabin | 687 | `Unknown` | 0 |
| Embarked | 2 | Mode (`S`, Southampton) | 0 |
| **Total** | **866** | | **0** |

All 891 records were retained. The age and port replacements are estimates, and `Unknown` does not represent a known cabin.

## Power BI Measures

The semantic model contains a table named `Titanic` and three DAX measures:

```dax
Passengers = COUNTROWS(Titanic)

Survivors = SUM(Titanic[Survived])

Survival Rate = DIVIDE([Survivors], [Passengers])
```

The Power BI project is supplied in PBIP format, with the Power Query M scripts included for reproducibility.

## Excel Dashboards

The workbook contains two separate dashboards, each with **five charts and four KPI cards**. Their calculations are stored in the `Analysis` worksheet and sourced from the `Clean Data` worksheet, which contains the Excel table `TitanicCleaned`.

### 1. Survival Analysis Dashboard

A dark-themed dashboard focused on passenger survival and differences between demographic groups.

![Titanic Survival Analysis Dashboard](Images/Survival_Dashboard.png)

**Key performance indicators**

| Total Passengers | Survivors | Non-Survivors | Survival Rate |
| ---: | ---: | ---: | ---: |
| 891 | 342 | 549 | 38.4% |

**Charts**

1. Survival outcomes — doughnut chart.
2. Survival count by sex — clustered column chart.
3. Survival rate by ticket class — column chart.
4. Survival rate by age group — column chart.
5. Survival rate by embarkation port — column chart.

### 2. Passenger Profile Dashboard

A light, mint-themed dashboard focused on passenger composition and travel characteristics.

![Titanic Passenger Profile Dashboard](Images/Passenger_Dashboard.png)

**Key performance indicators**

| Total Passengers | Mean Age | Mean Fare | Traveling Alone |
| ---: | ---: | ---: | ---: |
| 891 | 29.4 years | £32.20 | 537 |

**Charts**

1. Passengers by ticket class — column chart.
2. Passengers by embarkation port — column chart.
3. Passenger age distribution — column chart.
4. Mean fare by ticket class — column chart.
5. Travel party composition — doughnut chart.

## Key Findings

- **38.4%** of the passengers in the dataset survived.
- Female passengers had a survival rate of **74.2%**, compared with **18.9%** for male passengers.
- First-class passengers had a survival rate of approximately **63.0%**, compared with **24.2%** for third-class passengers.
- Third class was the largest ticket class, with **491 passengers**.
- Southampton was the most common embarkation port, with **646 passengers** after imputation.
- **537 passengers (60.3%)** traveled without a sibling, spouse, parent, or child recorded aboard.

These findings describe associations in the supplied sample, not all Titanic passengers or proof of causality. Median imputation also increases the number of records in the 18–29 age group.

## Repository Structure

```text
Titanic-Data-Analysis/
├── Data/
│   └── Titanic_Cleaned.csv
├── Excel/
│   └── Titanic_Dashboards.xlsx
├── PowerBI/
│   └── Titanic_PowerBI_Project.zip
├── Images/
│   ├── Survival_Dashboard.png
│   └── Passenger_Dashboard.png
└── README.md
```

## How to Use

1. Download the cleaned dataset from the `Data` folder.
2. Open the Excel workbook in the `Excel` folder to explore both dashboards and their supporting formulas.
3. Extract the Power BI project ZIP into a new folder, keeping the project files together.
4. Open `Titanic.pbip` in Power BI Desktop and use **Transform data** to inspect the Power Query steps.
5. If the PBIP project cannot be loaded, create a blank query in Power BI Desktop and paste the included `PowerQuery.m` into the Advanced Editor.

**Power BI compatibility note:** The PBIP project was assembled outside Power BI Desktop and has not been opened or refreshed in the native Windows application. The included M scripts provide an alternative way to reproduce the cleaning workflow.

## Author

**Abdallah Ismail Mohammed Khairy**  
Computer Science Student | Data Analysis  
Faculty of Computers and Informatics, Zagazig University
