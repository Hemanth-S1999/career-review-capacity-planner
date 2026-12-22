# Career Review Capacity Planner

**How should HR distribute 50 career-review slots across departments?** This portfolio project uses Python and Power BI to compare two allocation rules and show how review capacity and eligibility assumptions affect the backlog.

![Career Review Capacity Planner preview showing three KPIs, department coverage, capacity scenarios, and review backlog](assets/dashboard_preview.png)

*Portfolio preview recreated from the exported data. The interactive report is in [HRA_PB.pbix](powerbi/HRA_PB.pbix).*

## What the analysis found

At the three-year cutoff, **296 of 1,233** employee records in the planning population met the review rule. With **50 slots**, HR could schedule **16.9%** of cases and would have **246** remaining.

| Review slots | Cases remaining | Gap by headcount | Gap by review cases |
| ---: | ---: | ---: | ---: |
| 25 | 271 | 1.4 pp | 0.3 pp |
| 50 | 246 | 2.7 pp | 0.5 pp |
| 100 | 196 | 3.9 pp | 0.7 pp |

The coverage gap is the highest department coverage rate minus the lowest, measured in percentage points (pp). Allocating by review cases made coverage more even at every tested capacity. At 50 slots, it moved two slots from Research & Development to Sales and reduced the gap from **2.7 to 0.5 pp**.

## How it works

1. Filter to records marked as non-attrited in the sample. Flag those with at least three years in their current role and at least three years since their last promotion.
2. Allocate slots one at a time with a highest-averages rule. Each department's score is its weight divided by one plus the slots it has already received. The weight is either headcount or review-case count. Each department's case count caps its allocation.
3. Test **25, 50, and 100** slots at a three-year cutoff, then test **two to five years** at 50 slots.
4. Build the Power BI charts and three DAX KPI measures, then use DAX Query View to check which capacity meets the example constraints.

The threshold is an illustrative rule for planning a career conversation. A real program would require verified employee history, prior review dates, and an HR policy.

## Project files

| File | Purpose |
| --- | --- |
| [HR_py.ipynb](notebooks/HR_py.ipynb) | Python analysis, allocation rules, scenario tests, and summary CSV export |
| [HRA_PB.pbix](powerbi/HRA_PB.pbix) | Power BI report, three DAX KPI measures, and a saved DAX query |
| [Power BI data](powerbi/data/) | Three aggregate CSVs used by the report |
| [Career_Review_Theme.json](powerbi/Career_Review_Theme.json) | Reusable Power BI theme |

## Reproduce the analysis

1. Download `HR-Employee-Attrition.csv` from the source dataset and put it inside the `notebooks/` folder. The repository includes department and scenario aggregates. [HR Analytics dataset on Kaggle](https://www.kaggle.com/datasets/rishikeshkonapure/hr-analytics-prediction)
2. From the repository root, run `python -m pip install -r requirements.txt`.
3. Open the notebook with a Python kernel and run the cells in order. It writes the three summary CSVs to `powerbi/data/`.
4. Open the PBIX in Power BI Desktop to view the saved report. To refresh on another computer, point each CSV source to the matching file in `powerbi/data/` using Power Query or Data source settings.

Built by **Hemanth S** using Python, pandas, matplotlib, Power BI, and DAX.
