


# Loan Default Analysis | Power BI Dashboard

A brief description of what this project does and who it's for

Dashboard Link : https://app.powerbi.com/links/n26oBZR4B7?ctid=80e8517a-22e7-411f-a9be-edfbbc275d01&pbi_source=linkShare

## Problem Statement

The objective of this project is to analyze loan distribution, borrower demographics, financial profiles, and loan default patterns using Microsoft Power BI.

Financial institutions need to understand how loan amounts vary across different purposes, how borrower characteristics relate to lending patterns, and how default rates change across employment categories and different years.

This dashboard provides an interactive analytical view of loan-related data through three report pages:

1. Loan Default Overview
2. Applicant Demographics & Financial Profile
3. Financial Risk Metrics

The analysis focuses on identifying patterns in loan distribution, evaluating borrower profiles, monitoring changes in loan amounts and defaults, and understanding the relationship between credit scores, income brackets, and employment types.

---

## Steps Followed

- **Step 1: Data Integration**

  The loan dataset was connected to Microsoft Power BI using Power BI Dataflows to establish the data preparation and integration workflow.

- **Step 2: Data Preparation using Power Query**

  Power Query Editor was used to inspect the dataset and prepare the data for analysis.

  The columns and their data types were reviewed to ensure that numerical, categorical, and financial fields could be used appropriately in the report.

- **Step 3: Data Quality Check**

  The dataset was reviewed for data quality issues, including missing values, errors, and inconsistencies.

  Data fields required for loan calculations, borrower segmentation, and financial analysis were prepared for use in the dashboard.

- **Step 4: Data Transformation**

  The data was organized around important analytical categories, including:

  - Loan Purpose
  - Employment Type
  - Age Group
  - Education
  - Marital Status
  - Credit Score Category
  - Income Bracket
  - Mortgage Status
  - Year

- **Step 5: Data Loading and Modeling**

  The prepared data was made available for reporting in Power BI.

  The relevant numerical and categorical fields were used to support financial calculations and comparisons across different borrower segments.

- **Step 6: DAX Measures and Calculations**

  DAX was used to support financial analysis and create the calculations required for the dashboard.

  The analytical metrics included:

  - Total Loan Amount
  - Default Rate
  - Average Income
  - Average Loan Amount
  - Median Loan Amount
  - Year-over-Year (YOY) Loan Amount Change
  - Year-over-Year (YOY) Default Loan Change
  - Year-to-Date (YTD) Loan Amount

- **Step 7: Dashboard Development – Loan Default Overview**

  The first report page was developed to understand loan distribution and default patterns.

  The following visualizations were added:

  - Loan Amount by Purpose
  - Default Rate by Year
  - Average Income by Employment Type
  - Default Rate by Employment Type
  - Loan Amount across Age Groups

- **Step 8: Dashboard Development – Applicant Demographics & Financial Profile**

  The second report page was created to analyze the relationship between applicant characteristics and financial metrics.

  The following visualizations were added:

  - Mortgage Status Comparison
  - Loan by Education
  - Average Loan Amount (High Credit) by Age Group & Marital Status
  - Median Loan Amount by Credit Score Category
  - Total Loan Amount (Adults) by Credit Score Bins

- **Step 9: Dashboard Development – Financial Risk Metrics**

  The third report page focuses on financial changes and borrower segmentation.

  The following visualizations were added:

  - YOY Loan Amount Change by Year
  - YOY Default Loan Change by Year
  - YTD Loan Amount by Credit Score Bins and Marital Status
  - Loan Amount Distribution by Income Bracket and Employment Type

- **Step 10: Data Visualization and Report Design**

  Different Power BI visuals were used to make the analysis easier to understand.

  Line and area charts were used for trend analysis, donut charts for category comparisons, and flow-based visuals for understanding loan distribution across multiple borrower segments.

---

## Dashboard Analysis & Insights

### 1. Loan Default Overview

This page provides an overview of loan amounts, default patterns, and average income across different categories.

#### A. Loan Amount by Purpose

| Loan Purpose | Displayed Value |
|---|---:|
| Home | 6,545M |
| Business | 6,522M |
| Education | 6,511M |
| Auto | 6,501M |
| Other | 6,498M |

**Observation:**

- Home loans represent the highest displayed loan amount at 6,545M.
- Business loans account for 6,522M.
- Other loan purposes account for the lowest displayed amount at 6,498M.

#### B. Default Rate by Year

| Year | Displayed Value |
|---|---:|
| 2013 | 42,785 |
| 2014 | 42,122 |
| 2015 | 42,521 |
| 2016 | 42,705 |
| 2017 | 42,377 |
| 2018 | 42,837 |

**Observation:**

- The displayed value reaches its highest point in 2018.
- The lowest value is observed in 2014.
- The yearly metric fluctuates throughout the analyzed period.

#### C. Average Income by Employment Type

| Employment Type | Average Income |
|---|---:|
| Full-time | 82,890 |
| Self-employed | 82,447 |
| Part-time | 82,389 |
| Unemployed | 82,272 |

**Observation:**

- Full-time applicants have the highest average income.
- Unemployed applicants have the lowest average income among the displayed categories.

#### D. Default Rate by Employment Type

| Employment Type | Default Rate |
|---|---:|
| Unemployed | 0.0339 |
| Part-time | 0.0301 |
| Self-employed | 0.0286 |
| Full-time | 0.0236 |

**Observation:**

- Unemployed applicants have the highest displayed default rate of 3.39%.
- Part-time applicants follow with 3.01%.
- Self-employed applicants have a default rate of 2.86%.
- Full-time applicants have the lowest displayed default rate of 2.36%.

This highlights employment type as an important category to examine while evaluating borrower risk.

#### E. Loan Amount by Age Group

| Age Group | Displayed Value |
|---|---:|
| Adults | 127,901 |
| Middle Age Adults | 127,459 |
| Senior Citizens | 127,355 |
| Teen | 126,674 |

**Observation:**

- Adults have the highest displayed loan amount.
- Teen has the lowest displayed loan amount among the categories.

---

### 2. Applicant Demographics & Financial Profile

This page focuses on borrower demographics, education, mortgage status, and credit score categories.

#### A. Mortgage Status Comparison

The mortgage-related visual compares applicants across True and False categories.

**Observation:**

- The displayed values are approximately 3.12bn–3.14bn.
- Both categories show relatively close values across the two displayed series.

The comparison shows a relatively small difference in the displayed financial values between the two categories.

#### B. Loan by Education

| Education | Displayed Value |
|---|---:|
| Bachelor's | 64,366 |
| High School | 63,903 |
| Master's | 63,541 |
| PhD | 63,537 |

**Observation:**

- Bachelor's degree holders have the highest displayed value.
- High School follows.
- Master's and PhD categories have comparatively lower values.

#### C. Average Loan Amount (High Credit) by Age Group & Marital Status

- Overall displayed average: 127.52K.
- Displayed category values range from approximately 126.74K to 128.57K.
- The differences between the displayed values are relatively small.

**Observation:**

The average loan amount within the high-credit segment remains relatively similar across the displayed age groups and marital status categories.

#### D. Median Loan Amount by Credit Score Category

| Credit Score Category | Median Loan Amount |
|---|---:|
| Low | 126,397 |
| Medium | 127,764 |
| Very Low | 127,515 |
| High | 127,149 |

**Observation:**

- Medium credit score category has the highest median loan amount at 127,764.
- Very Low follows at 127,515.
- High has a median loan amount of 127,149.
- Low has the lowest median loan amount at 126,397.

#### E. Total Loan Amount (Adults) by Credit Score Bins

| Credit Score Bin | Total Loan Amount |
|---|---:|
| Medium | 4.6bn |
| High | 4.5bn |
| Very Low | 2.3bn |
| Low | 1.1bn |

**Observation:**

- Medium credit score applicants account for the highest displayed total loan amount.
- High credit score applicants follow closely.
- Very Low and Low categories account for comparatively smaller loan amounts.

---

### 3. Financial Risk Metrics

This page focuses on year-over-year financial changes and the relationship between loan amounts, credit score categories, marital status, income brackets, and employment types.

#### A. YOY Loan Amount Change by Year

| Year | Displayed Change |
|---|---:|
| 2013 | 0.0 |
| 2014 | -1.5 |
| 2015 | 1.3 |
| 2016 | 0.0 |
| 2017 | -1.1 |
| 2018 | 1.7 |

**Observation:**

- The highest positive change is observed in 2018 at 1.7.
- The largest negative change occurs in 2014 at -1.5.
- 2015 also shows a positive change of 1.3.
- The metric returns to 0.0 in 2016.

#### B. YOY Default Loan Change by Year

| Year | Displayed Change |
|---|---:|
| 2013 | 0.0 |
| 2014 | -2.6 |
| 2015 | 2.7 |
| 2016 | 0.8 |
| 2017 | -2.8 |
| 2018 | 1.9 |

**Observation:**

- 2015 records the highest positive change at 2.7.
- 2017 records the largest negative change at -2.8.
- 2018 shows another positive movement of 1.9.

The comparison highlights fluctuations in default-related financial metrics over the analyzed years.

#### C. YTD Loan Amount by Credit Score Bins and Marital Status

This visualization compares year-to-date loan amounts across credit score categories and marital status groups: Divorced, Married, and Single.

**Observation:**

- Medium and High credit score bins show the largest displayed loan amounts, with values reaching approximately 0.67bn.
- Very Low credit score bins show values around 0.32bn–0.36bn.
- Low credit score bins show the smallest displayed values, approximately 0.17bn across the marital status categories.

This analysis helps compare loan distribution across credit score and marital status segments.

#### D. Loan Amount by Income Bracket and Employment Type

The flow visualization represents the distribution of loan amounts across three income brackets:

- High Income
- Medium Income
- Low Income

These income groups are further divided into employment categories:

- Full-time
- Part-time
- Self-employed
- Unemployed

**Observation:**

The visualization provides a segmented view of how loan amounts are distributed across different income and employment combinations.

It allows financial analysts to examine borrower groups at the intersection of income level and employment status rather than evaluating these characteristics independently.

---

## Overall Project Insights

Based on the three dashboard pages, the following observations can be made:

1. **Employment and Default Risk:** Unemployed applicants have the highest displayed default rate, while full-time applicants have the lowest.

2. **Loan Distribution by Purpose:** Home loans have the highest displayed loan amount among the analyzed purposes.

3. **Income and Employment:** Full-time applicants have the highest average income among the employment categories.

4. **Credit Score Analysis:** Medium credit score applicants account for the largest displayed total adult loan amount.

5. **Education and Borrowing:** Bachelor's degree holders have the highest displayed value in the education comparison.

6. **Yearly Financial Trends:** Both loan amount and default-related metrics show fluctuations across the analyzed years.

7. **Borrower Segmentation:** Combining income brackets, employment type, credit score, and marital status provides a more detailed understanding of loan distribution across borrower segments.

---

## Conclusion

This project demonstrates the use of Power BI Dataflows, Power Query, and DAX to develop a multi-page financial analytics dashboard.

By analyzing loan purposes, employment categories, borrower demographics, credit scores, and yearly financial changes, the dashboard provides a structured view of loan distribution and default-related patterns.

The insights can help financial analysts monitor lending patterns, understand borrower segments, and identify areas that may require further credit risk investigation.

---

## Tools & Technologies Used

- Microsoft Power BI
- Power BI Dataflows
- Power Query
- DAX (Data Analysis Expressions)
- Data Visualization

---

## Dashboard Screenshots

### Page 1: Loan Default Overview

![Loan Default Overview](https://github.com/Khushi-git-ds/Insight360/blob/main/Screenshot%202026-12-01%20003916.png)

### Page 2: Applicant Demographics & Financial Profile

![Applicant Demographics & Financial Profile](https://github.com/Khushi-git-ds/Insight360/blob/main/Screenshot%202026-12-01%20003944.png)

### Page 3: Financial Risk Metrics

![Financial Risk Metrics](https://github.com/Khushi-git-ds/Insight360/blob/main/Screenshot%202026-12-01%20004004.png)

---

**Project Category:** Data Analytics | Financial Analytics | Credit Risk Analysis

**Developed Using:** Microsoft Power BI | Power Query | DAX | Power BI Dataflow
