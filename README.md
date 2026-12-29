# EXCEL-Bike_Buyers-Customer-Behaviour-and-Market-Segmentation-Analysis
Analyze customer demographics, income, lifestyle and geographical characteristics to identify patterns associated with bicycle purchases and recommend potential customer segments for targeted marketing.
# Data Dictionary – Bike Buyers Dataset

## Dataset Description

The Bike Buyers dataset contains customer demographic, financial, lifestyle and geographical information along with their bicycle purchase status.

The dataset is used to analyze customer purchasing behaviour and identify potential customer segments for targeted marketing.

## Dataset Information

- Original records: 1,026
- Unique customer records: 1,000
- Duplicate records removed: 26
- Original attributes: 13
- Cleaned attributes: 13, including one derived attribute
- Missing values: None identified in the inspected columns

## Column Definitions

| Column | Data Type | Description |
|---|---|---|
| ID | Integer | Unique customer identifier |
| Marital Status | Categorical | Customer marital status |
| Gender | Categorical | Customer gender |
| Income | Integer | Annual customer income; currency not specified |
| Children | Integer | Number of children |
| Education | Categorical | Customer education category |
| Occupation | Categorical | Customer occupational category |
| Home Owner | Categorical | Home ownership status |
| Cars | Integer | Number of cars owned |
| Commute Distance | Categorical | Customer commuting distance |
| Region | Categorical | Customer geographical region |
| Age | Integer | Customer age in years |
| Age Brackets | Categorical | Derived customer age segmentation |
| Purchased Bike | Categorical | Indicates whether the customer purchased a bike |

## Categorical Values

**Marital Status:** Married, Single

**Gender:** Male, Female

**Education:** Bachelors, Graduate Degree, High School, Partial College, Partial High School

**Occupation:** Clerical, Management, Manual, Professional, Skilled Manual

**Home Owner:** Yes, No

**Commute Distance:** 0-1 Miles, 1-2 Miles, 2-5 Miles, 5-10 Miles, 10+ Miles

**Region:** Europe, North America, Pacific

**Purchased Bike:** Yes, No

## Derived Variables

### Age Brackets

| Age Range | Category |
|---|---|
| 0–30 | Young 0–30 |
| 31–54 | Middle Age 31–54 |
| 55+ | Senior 55+ |

## Data Quality

- Duplicate records were identified and removed.
- Categorical abbreviations were standardized.
- Age brackets were created for customer segmentation.
- No missing values were identified in the inspected columns.
- Customer IDs were checked for uniqueness after cleaning.

## Analytical Purpose

The dataset supports analysis of:

- Customer purchase behaviour
- Demographic segmentation
- Income and occupation patterns
- Lifestyle and commuting behaviour
- Regional purchasing patterns
- Potential customer segments for targeted marketing
