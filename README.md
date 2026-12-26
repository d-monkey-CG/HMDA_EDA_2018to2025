# Mortgage Approval Analysis: HMDA Data (2018–2025)

Final report: https://docs.google.com/document/d/17cVWu9E9xPGCeXm7hQpR3DpDZPBuYsbzmfBWkbeHSXo/edit?usp=sharing

Slideshow: https://docs.google.com/presentation/d/191zINzg988Dnel5aYpOuM9u-brmS1dl3yanUIrnqvFg/edit?usp=sharing

## Project Overview

This project analyzes mortgage application approval patterns in the United States using data from the Home Mortgage Disclosure Act (HMDA). The objective is to investigate the relationship between applicant financial characteristics and mortgage approval outcomes, with particular attention to debt-to-income (DTI) ratios, loan amounts, applicant income, and mortgage loan types.

The analysis also examines changes in mortgage approval patterns between 2018 and 2025, focusing on the decline in mortgage denial rates observed during 2020 and 2021 and whether these trends differed across conventional, FHA, VA, and USDA/RHS loan programs.

The project combines cloud data warehousing, SQL-based data transformation, exploratory data analysis (EDA), and statistical modeling to identify patterns in mortgage lending outcomes.

## Objectives

- Analyze mortgage approval and denial trends across the United States from 2018–2025.
- Investigate the relationship between applicant debt-to-income ratios and mortgage approval probability.
- Examine how loan amounts and applicant income relate to approval outcomes.
- Compare approval patterns across conventional and government-backed mortgage programs.
- Investigate changes in approval patterns during 2020 and 2021.
- Apply logistic regression to evaluate the relationship between financial characteristics, loan types, and mortgage approval outcomes.

## Technology Stack

| Technology | Application |
|---|---|
| Google BigQuery | Cloud data warehouse and data storage |
| dbt Studio | SQL transformations, data modeling, and data mart management |
| SQL | Data extraction, filtering, and transformation |
| Google Colab | Exploratory data analysis and statistical analysis |
| Python | Data processing, visualization, and logistic regression |
| Pandas / NumPy | Data manipulation and numerical analysis |
| Statsmodels | Generalized linear models and logistic regression |
| Microsoft Excel | Results presentation and data visualization |
| Microsoft Word | Research documentation and final reporting |

## Project Architecture

```text
HMDA Mortgage Application Data
              |
              v
      Google BigQuery
       Cloud Warehouse
              |
              v
          dbt Studio
    SQL Transformations
     Analytical Data Marts
              |
              v
       Google Colab
       Python / Pandas
              |
              v
  Exploratory Data Analysis
     Statistical Modeling
      Logistic Regression
              |
              v
     Microsoft Excel
     Microsoft Word
    Results & Reporting
```

## Skills Demonstrated

- Cloud data warehousing
- SQL querying and data transformation
- dbt data modeling and data mart development
- Analytical data preparation
- Exploratory data analysis
- Python-based statistical analysis
- Generalized linear models (GLM)
- Logistic regression and interaction effects
- Data interpretation and research documentation
- Business intelligence and analytical reporting

## Data Source

**Home Mortgage Disclosure Act (HMDA)**

HMDA mortgage application data provides information about mortgage lending activity, including applicant characteristics, loan characteristics, and application outcomes.

Source: [Consumer Financial Protection Bureau – HMDA Data](https://www.consumerfinance.gov/data-research/hmda/)

## Limitations

This project examines statistical associations between mortgage application characteristics and approval outcomes. Logistic regression results should not be interpreted as evidence of causation.

The analysis is also subject to limitations associated with the available HMDA variables, missing data, applicant characteristics not captured in the model, and differences in lending practices across mortgage programs and years.

## Project Status

Completed analytical modeling and reporting. Further work may include additional model diagnostics, adjusted approval probability comparisons, and expanded analysis of applicant demographic and geographic characteristics.

