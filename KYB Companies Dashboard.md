# KYB Companies Dashboard — Power BI

![KYB Companies Dashboard](kyb_dashboard.png)

A Know Your Business (KYB) dashboard built from company registry data. It gives a quick, verifiable view of 300 companies by location, VAT status, and age.

## Key Results

| Metric | Value |
| :--- | :--- |
| Total Companies | 300 |
| Total Employees | 8,505 |
| Total Sales Volume | €2.1bn |

*Main insight:* Most companies are young, with a long tail of older companies. Companies are spread across provinces, and VAT status splits cleanly into Yes / No / Blank.

## Files

| File | What it is |
| :--- | :--- |
| kyb_dashboard.pbix | Full Power BI file — open in Power BI Desktop to explore, filter, and audit |
| kyb_dashboard.png | Dashboard screenshot |

> Privacy note: Raw data is kept private. The shared version uses masked IDs and no addresses.

## How It Was Built

### 1. Excel Cleaning — Power Query

Source file cleaned in Excel / Power Query before it ever reached Power BI:

1. *Fixed data types*
   - PostCode and NationalID → Text, so leading zeros are not lost
   - YearStarted and EmployeesTotal → Whole Number
   - SalesVolumeEuros → Decimal Number

2. *Created new columns*
   - CompanyAge = 2026 - [YearStarted]
   - NationalID_Masked = "***" & Text.End([NationalID], 4)
   - Later grouped into Age Groups: 0 to 5, 6 to 10, 11 to 20, 21+

3. *Removed private columns for the portfolio version*
   - Removed NationalID, Address1, Address2
   - Kept only NationalID_Masked
   - Original raw file kept separately and not published

4. *Saved the cleaned file as* kyb_cleaned.xlsx

### 2. Power BI — Data Model

Loaded kyb_cleaned.xlsx into Power BI Desktop and created 3 DAX measures:

```dax
Total Companies = COUNTROWS('kyb_sample')
Total Employees = SUM('kyb_sample'[EmployeesTotal])
Total Sales = SUM('kyb_sample'[SalesVolumeEuros])
