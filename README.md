# Insurance Claims Analytics Dashboard (SQL Server + Power BI)

## Overview
A three-page interactive Power BI dashboard that analyses 10,000 insurance policy records for Kavach Insurance Pvt. Ltd. It tracks premiums, claims and settlements, and compares them across policy types and customer groups.

## Business Questions
* How much premium is collected, and how much is claimed and settled?
* What share of policies have a claim, and how does it differ by policy type and age group?
* How do premiums and claims change from month to month?
* How are claims split between settled, pending and rejected?

## Dashboard Screenshots

### Overview
![Overview page](Screenshot%202026-12-24%20205823.png)

### Claims
![Claims page](Screenshot%202026-12-24%20205800.png)

### Policy Details
![Policy Details page](Screenshot%202026-12-24%20205729.png)

## Key Metrics

| Metric | Value |
|---|---|
| Policies | 10,000 |
| Total premium | 6M |
| Total coverage | 600M |
| Claims | 5,646 |
| Claimed amount | 16.9M |
| Settled amount | 10.1M |
| Pending amount | 6.8M |
| Claim rate | 56.5% |
| Settled loss ratio | 169.1% |
| Incurred loss ratio | 283.0% |

**Definitions**
* **Claim rate:** claims divided by policies.
* **Settled loss ratio:** settled amount divided by total premium.
* **Incurred loss ratio:** claimed amount (including pending) divided by total premium.

## Key Insights
* Settled claims are about 1.7 times the total premium.
* Auto has the highest claim rate (57.8%) among policy types.
* Travel is the largest policy type, with about 41% of policies.
* Rejected claims are recorded with a claim amount of zero, so the value of rejected claims cannot be analysed.

## Recommendations
* Review premium pricing against settled claims for each policy type.
* Track pending claims, which are worth 6.8M.
* Record the requested amount and reason for rejected claims.

## Process
1. **Source:** loaded the `InsuranceData` table from a SQL Server database.
2. **Cleaning (Power Query):** removed duplicate rows and set date and number formats.
3. **Modelling:** linked the data to a Calendar table by policy start date and claim date.
4. **Measures (DAX):** created KPIs, age groups, premium bands and days to claim.
5. **Dashboard:** built three pages with filters for policy type, gender, age group, claim status and policy start date.

## Tools
SQL Server, Power BI Desktop, Power Query, DAX

## Files
| File | Description |
|---|---|
| `Insurance.pbix` | Power BI report |
| `InsuranceData.csv` | Dataset |
| `Screenshot *.png` | Dashboard images |

## How to View
Download `Insurance.pbix` and open it in Power BI Desktop (Windows). The data is already loaded. Refreshing it requires your own SQL Server copy of the data and an updated data source setting.
