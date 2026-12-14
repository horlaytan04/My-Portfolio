# Credit Risk Dashboard — Power BI

An interactive Power BI report for reviewing loan applications, borrower demographics, loan portfolio composition, and default risk.

## Dashboard pages

The project includes screenshots for these five report pages:

### 1. Executive Overview

Summary cards show total loan applications, total loan amount, defaulted loans, and default rate. The page also breaks applications down by loan status, loan grade, and loan purpose.

![Executive Overview](Executive%20Overview.png)

### 2. Credit Risk Analysis

Compares default rates across home ownership, prior default history, employment length, and borrower age. An age group slicer supports focused exploration.

![Credit Risk Analysis](Credit%20Risk%20Analysis.png)

### 3. Borrower Demographics

Explores application counts by borrower age group and home ownership, alongside default rate by income group.

![Borrower Demographics](Borrower%20Demographics.png)

### 4. Loan Portfolio Analysis

Reviews average loan amount by loan purpose, loan amount by home ownership and purpose, and average loan-to-income by loan grade.

![Loan Portfolio Analysis](Loan%20Portfolio%20Analysis.png)

### 5. Interest Rate & Financial Risk

Compares average interest rates by loan grade and default rates across interest-rate bands, loan-to-income bands, and loan grades.

![Interest Rate & Financial Risk](Interest%20Rate%20%26%20Financial%20Risk.png)

## Tools

- **Microsoft Power BI Desktop** — report model, measures, slicers, and visualizations.
- **Credit risk dataset** — `credit_risk_dataset.csv`, supplied in [credit_risk_dataset.zip](credit_risk_dataset.zip).

## Data preparation and workflow

1. **Load the source data.** The included CSV has 32,581 records and 12 fields, including borrower age, income, employment length, loan amount, interest rate, loan purpose, grade, loan status, and prior default history.
2. **Prepare the report model.** The Power BI report uses a table named `credit risk cleaned`. It also uses grouped fields for age, income, interest-rate, and loan-to-income bands.
3. **Review data quality.** In the included source CSV, `person_emp_length` has 895 blank values and `loan_int_rate` has 3,116 blank values. The source also contains an employment-length value of `123.0`, which merits review. The PBIX does not expose a separate, readable log of its cleaning steps, so this README does not claim whether those values were removed, replaced, or retained.
4. **Analyze loan risk.** The report summarizes loan applications and amounts, defaulted loans, default rate, average interest rate, and average loan-to-income across borrower and loan categories.
5. **Build interactive visuals.** KPI cards, bar and column charts, line charts, a donut chart, and slicers present the analysis across the five report pages shown above.

The repository includes the source archive and finished PBIX, but not a separate Power Query transformation log or documented missing-value policy. Exact cleanup rules therefore cannot be reproduced from the repository alone.

## Tools

- **Microsoft Power BI Desktop** — report model, interactive pages, and visualizations.

