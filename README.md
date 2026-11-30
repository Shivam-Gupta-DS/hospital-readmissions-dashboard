# Hospital Quality & Readmissions Analytics Dashboard

A 3-page Power BI report on 30-day hospital readmissions in US acute care hospitals. It answers one question: **which hospitals and groups have more readmissions than expected, and what is that linked to?**

**Tools:** Power BI, DAX, Data Modeling (Star Schema), Excel, Pivot Tables

![Overview](images/page1_overview.png)

## Data
- **Source:** CMS Provider Data Catalog, Hospital Readmissions Reduction Program (HRRP), FY 2026, joined to Hospital General Information (both from [data.cms.gov/provider-data](https://data.cms.gov/provider-data/)).
- **Period:** discharges from 07/2021 to 06/2024.
- **Size:** 3,055 hospitals, 6 conditions, **11,720 results with an excess readmission ratio**, 2,335,917 discharges.
- **Excess readmission ratio:** predicted readmissions divided by expected readmissions. Above 1.00 means more readmissions than expected for that hospital's patients. Below 1.00 means fewer.

## Data model
A star schema with one fact table and two dimensions, all one-to-many with single-direction filtering:

| Table | Role | Key |
|---|---|---|
| `Fact_Readmissions` | one row per hospital and condition | Facility ID, Measure Name |
| `Dim_Hospital` | name, state, ownership, star rating, type | Facility ID |
| `Dim_Condition` | the 6 conditions, with a short label | Measure Name |

Calculated columns: `Ownership Group` (Non-profit, Proprietary, Government, Other), `Ratio Band` and `Ratio Band Order` (histogram buckets), `Condition Short`.

Main DAX measures:

```
Avg Excess Ratio   = AVERAGE ( Fact_Readmissions[Excess Readmission Ratio] )
Results With Ratio = COUNT ( Fact_Readmissions[Excess Readmission Ratio] )
% Above Expected   = DIVIDE ( [Above Expected Results], [Results With Ratio] )
Gap vs 1           = IF ( ISBLANK ( [Avg Excess Ratio] ), BLANK (), [Avg Excess Ratio] - 1 )
```

`Watch Rank` ranks only 1 and 2-star hospitals with at least 4 results, so a Top N filter can't cut the list down before the other filters apply. `State Rank High` and `State Rank Low` pick the top and bottom 5 states with at least 100 results.

## What the report shows

**Page 1, Overview.** 48.15% of the 11,720 results are above expected, and the average ratio is 1.002, so the system as a whole sits at about 1.00. The spread is by **star rating**: 72.6% of 1-star results are above expected, against 30.7% of 5-star results, and the average ratio falls steadily from 1.048 to 0.966.

![Drivers](images/page2_drivers.png)

**Page 2, Drivers.**
- **Ownership:** proprietary hospitals are the only clear gap, at an average ratio of 1.017 and 54.9% of results above expected, against 46.5% for private non-profit hospitals.
- **Condition:** all six conditions sit within 46.8% to 49.9% above expected, so no single condition drives the pattern.
- **Small groups:** Tribal (10 results) and Federal (39) are too small to trust.

![Where to act](images/page3_where_to_act.png)

**Page 3, Where to act.**
- **States:** of 33 states with at least 100 results, the average ratio runs from Massachusetts (+0.034) to Oregon (-0.040).
- **Watch list:** eight 1 and 2-star hospitals with at least 4 results, led by Oroville Hospital (CA) at 1.248 and St Lucie Medical Center (FL) at 1.201.
- **Review first:** 1 and 2-star hospitals account for 3,164 results.

## Limitations
- The CMS star rating **already includes readmission measures**, so rating and ratio are linked by design. The star-rating pattern is partly built in and is not an independent finding.
- This is observational public data. The report shows **patterns, not proven causes**, and a ratio above 1.00 is not a verdict on care quality.
- 245 results are from unrated hospitals and 39 results are from hospitals missing from General Information, so some visuals total 11,681 and not 11,720.
- Small groups (Tribal, Federal, Physician-owned) have few results, so their averages are unstable.
- Only acute care hospitals are covered. Every hospital that matches General Information is an acute care hospital.

## How to open
1. Open `hospital_quality_report.pbix` in Power BI Desktop.
2. Use the four slicers (State, Ownership, Star Rating, Condition). They are synced across all three pages.
3. A PDF export of all pages is in this folder as `hospital_quality_report.pdf`.

## Files
```
hospital-readmissions-dashboard/
  hospital_quality_report.pbix
  hospital_quality_report.pdf
  hospital_quality_analysis.xlsx
  Business Problem Statements.docx
  Hospital_Readmissions_theme.json
  Hospital_Readmissions_Walkthrough.pptx
  README.md
  images/
  data/
```
## Author

Shivam Gupta · [LinkedIn: linkedin.com/in/shivam-gupta-dsci/](https://www.linkedin.com/in/shivam-gupta-dsci/) · [Email: shivamgupta77399@gmail.com]
