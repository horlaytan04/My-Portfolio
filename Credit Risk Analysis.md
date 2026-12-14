# Credit Risk Dashboard — Power BI

An interactive report for exploring loan applications, borrower demographics, loan portfolio composition, and default risk.

## Project files

| File | Description |
| :--- | :--- |
| [Credit risk.pbix](Credit%20risk.pbix) | Power BI report. Open it with Power BI Desktop to explore the model and report pages. |
| [credit_risk_dataset.zip](credit_risk_dataset.zip) | Source dataset archive. |
| Dashboard screenshots | Five page previews are embedded below. |

## Tools

- **Microsoft Power BI Desktop** — report model, measures, slicers, and visualizations.
- **Credit risk dataset** — the included archive contains `credit_risk_dataset.csv`.

## Data preparation and workflow

1. **Load the source data.** The included CSV contains 32,581 records and 12 fields, including age, income, home ownership, employment length, loan purpose, loan grade, loan amount, interest rate, loan status, and credit history.
2. **Prepare the report model.** The Power BI report uses a table named `credit risk cleaned`. The report also uses grouped fields for age, income, interest-rate, and loan-to-income bands.
3. **Check data quality.** The source CSV has 895 blank values in `person_emp_length` and 3,116 blank values in `loan_int_rate`. It also includes an employment-length value of `123.0`, which should be reviewed. The PBIX does not expose a readable log of the individual cleaning steps, so the repository does not establish whether these values were removed, replaced, or retained.
4. **Analyze loan risk.** The report summarizes applications and loan amounts, defaulted loans, default rate, average interest rate, and average loan-to-income across borrower and loan categories.
5. **Visualize and explore.** KPI cards, bar and column charts, line charts, a donut chart, and slicers present the analysis across five report pages.

The repository includes the source archive and finished PBIX, but no separate Power Query transformation log or missing-value policy. Exact cleanup rules therefore cannot be reproduced from the repository alone.

## Dashboard pages

### 1. Executive Overview

Summary cards show total loan applications, total loan amount, defaulted loans, and default rate. Charts break applications down by loan status and loan grade, with additional loan-grade comparisons for default rate and average interest rate.

![Executive Overview](Executive%20Overview.png)

### 2. Credit Risk Analysis

Compares default rates by home ownership, prior default history, employment length, age, and loan purpose. Slicers support filtering by home ownership and prior default history.

![Credit Risk Analysis](Credit%20Risk%20Analysis.png)

### 3. Borrower Demographics

Explores application counts by age group and home ownership, plus default rate by income group. Age-group and income-group slicers support exploration.

![Borrower Demographics](Borrower%20Demographics.png)

### 4. Loan Portfolio Analysis

Reviews average loan amount and total loan amount by loan purpose, loan amount by home ownership, and average loan-to-income by loan grade. Slicers support filtering by loan purpose and grade.

![Loan Portfolio Analysis](Loan%20Portfolio%20Analysis.png)

### 5. Interest Rate & Financial Risk

Compares average interest rate by loan grade and default rates across interest-rate bands, loan-to-income bands, and loan grades. Grade and loan-status slicers are included.

![Interest Rate & Financial Risk](Interest%20Rate%20%26%20Financial%20Risk.png)
