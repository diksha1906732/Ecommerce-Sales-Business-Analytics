# Data Cleaning Report

## 1. Overview

This report documents the data cleaning process performed on the Olist E-commerce dataset.

The objective was to identify and handle duplicate records, inspect missing values, correct data types, validate numerical values, and prepare clean datasets for further analysis.

**Total datasets processed:** 9

## 2. Cleaning Operations Performed

### 2.1 Missing Value Analysis

Missing values were investigated across all nine datasets.

Important observations:

- Reviews dataset contained missing review titles and messages.
- Orders dataset contained missing approval and delivery timestamps.
- Products dataset contained missing category and product dimension information.
- Other datasets had no significant missing values.

**Action:** Missing values were preserved rather than deleting records or filling values with assumptions.

### 2.2 Duplicate Removal

Duplicate records were investigated in all nine datasets.

| Dataset | Duplicate Records Removed |
|---|---:|
| Customers | 0 |
| Geolocation | 261,831 |
| Order Items | 0 |
| Payments | 0 |
| Reviews | 0 |
| Orders | 0 |
| Products | 0 |
| Sellers | 0 |
| Category Translation | 0 |

The Geolocation dataset contained 261,831 exact duplicate records.

These duplicates were removed using `drop_duplicates()`.

### 2.3 Date Format Conversion

The following date columns were converted from string format to datetime format:

**Order Items**
- shipping_limit_date

**Reviews**
- review_creation_date
- review_answer_timestamp

**Orders**
- order_purchase_timestamp
- order_approved_at
- order_delivered_carrier_date
- order_delivered_customer_date
- order_estimated_delivery_date

The conversion was performed using `pd.to_datetime()`.

### 2.4 Numerical Value Validation

Numerical columns were checked for negative and zero values.

Important findings:

- Price: No negative or zero values.
- Freight Value: 383 zero values.
- Payment Value: 9 zero values.
- Product Weight: 4 zero values.
- Review Score: Valid values between 1 and 5.

Zero values were retained because they may have business meaning and should not be changed without further investigation.

### 2.5 Categorical Data Inspection

Categorical columns were inspected for inconsistent values.

The following were checked:

- Customer states
- Seller states
- Order statuses
- Payment types
- Review scores

No unnecessary category replacements were performed.

### 2.6 Date Consistency Validation

The following potential date inconsistencies were identified:

| Validation | Records |
|---|---:|
| Purchase after approval | 0 |
| Approval after carrier handover | 1,359 |
| Carrier handover after delivery | 23 |
| Delivery after estimated date | 7,827 |

The date inconsistencies were flagged for further investigation. Original timestamps were preserved.

Orders delivered after their estimated delivery dates were retained because they provide useful information about delivery delays.

## 3. Final Dataset Validation

After cleaning, the datasets had the following dimensions:

| Dataset | Rows | Columns |
|---|---:|---:|
| Customers | 99,441 | 5 |
| Geolocation | 738,332 | 5 |
| Order Items | 112,650 | 7 |
| Payments | 103,886 | 5 |
| Reviews | 99,224 | 7 |
| Orders | 99,441 | 8 |
| Products | 32,951 | 9 |
| Sellers | 3,095 | 4 |
| Category Translation | 71 | 2 |

**Total cleaned records: 1,370,461**

Validation confirmed:
- No exact duplicate records remained.
- Missing values were preserved.
- Date columns were converted successfully.
- Dataset dimensions were verified.

## 4. Exporting Cleaned Datasets

All nine cleaned datasets were exported as CSV files.

Output folder:

`01_Dataset/Cleaned_Data/`

The original raw datasets were kept unchanged.

## 5. Conclusion

The data cleaning process was completed successfully.

The nine datasets are now organized and prepared for the next stage of the project: Exploratory Data Analysis (EDA).

The identified missing values, zero values, and potential date inconsistencies have been documented for consideration during further analysis.