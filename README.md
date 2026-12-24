
# Insurance Claims Analytics Dashboard (Power BI)

## Overview
An interactive Power BI dashboard built to analyze insurance claims data, monitor claim settlement performance, and identify high-risk claim patterns across policy types, regions, and customer segments.

---

## Key Business Questions Answered
* What is the total claim volume, total claimed amount, and overall approval/rejection rate?
* Which policy types, regions, or claim categories drive the highest claim payouts?
* How do claim volumes and settlement times trend over time?
* What patterns indicate high-value or potentially fraudulent claims?

---

## Dashboard Preview
<!-- Replace the file paths below with the exact names of your screenshots in your repo -->
### Executive Summary
![Executive Summary](images/executive_summary.png)

### Claims Breakdown & Trends
![Claims Breakdown](images/claims_breakdown.png)

*(Optional: Add a link to a short walkthrough video or GIF here)*

---

## Key Metrics (KPIs) Tracked
* **Total Claims:** `[e.g., 12,450]`
* **Total Claim Amount:** `[e.g., $18.6M]`
* **Average Claim Value:** `[e.g., $1,494]`
* **Approval Rate:** `[e.g., 82.4%]`
* **Average Settlement Time:** `[e.g., 14 Days]`

---

## Tools & Techniques Used
* **Power BI Desktop:** Interactive visuals, slicers, bookmarks, and drill-through pages
* **Power Query (M):** Data cleaning, handling missing values, data type formatting, and transformations
* **DAX:** Custom measures for YoY growth, approval rates, rolling averages, and claim severity ratios
* **Data Modeling:** `[e.g., Star schema connecting Claims Fact table with Policy, Customer, and Date dimensions]`

---

## Key Insights
* `[Insight 1 — e.g., Auto insurance accounted for 48% of total claim payouts despite representing 35% of total policies.]`
* `[Insight 2 — e.g., Claims submitted during Q4 took 22% longer to settle than the annual average.]`
* `[Insight 3 — e.g., Top 3 regions contributed over 60% of high-severity claims.]`

---

## Project Structure
```text
Insurance-Claims-PowerBI-Dashboard/
├── images/                     # Dashboard screenshots
├── dataset/                    # Raw/cleaned dataset (if public)
├── Insurance_Claims.pbix       # Power BI report file
└── README.md                   # Project documentation
