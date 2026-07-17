# National Healthcare Readmissions Quality Dashboard

![Dashboard Preview](dashboard_preview.png)

An Excel dashboard analyzing Medicare Hospital Readmissions Reduction Program (HRRP) data to identify hospital performance patterns, penalty risk, and readmission trends across U.S. states and hospital sizes.

## Objective
Analyze CMS hospital readmission data to answer:
- Which hospitals/states have the best and worst readmission performance?
- Does hospital size impact readmission risk?
- What proportion of U.S. hospitals face Medicare financial penalties?
- How does Excess Readmission Ratio (ERR) vary by state and condition?

## Data Source
CMS Hospital Readmissions Reduction Program (HRRP), sourced via Kaggle: https://www.kaggle.com/datasets/jvstinjtvy/cms-hrrp
Original data: [data.cms.gov](https://data.cms.gov)

## Excel Skills Used

- 📊 **Pivot Tables** — aggregated raw discharge-level data into hospital/state/size-level summaries
- 🧮 **Power Pivot** — built relationships and measures across multiple data tables
- 🗺️ **Filled Map Chart** — visualized average ERR by state with a color gradient
- 🎚️ **Slicers** — enabled filtering the dashboard by readmission measure/condition (AMI, COPD, HF, PN, CABG, HIP-KNEE)
- 📈 **Chart Design** — bar and pie charts formatted for accurate, non-misleading visual comparison
- 🔢 **Data Cleaning & Formatting** — standardized decimal precision across raw and summary sheets

## Key Insights
1. Washington D.C. has the highest average ERR (1.057), followed by Arizona (1.026); New Mexico has the lowest (0.977). An ERR above 1.0 indicates liability to Medicare penalty; below 1.0 indicates superior performance.
2. Small hospitals average a higher ERR (1.029) than large hospitals (0.987), suggesting hospital size impacts readmission risk and care quality.Large Hospitals likely have better budgets,bigger care teams and smoother follow-up systems to prevent patients readmissions.
3. Approximately 54.6% of U.S. hospitals fall into the "Penalty Risk" category.
4. ERR is risk-standardized and condition-specific — a high ERR for one condition (e.g. Heart Failure) does not imply a high ERR for another condition at the same hospital.

## File Structure
- `MAIN_DASHBOARD` — summary dashboard with map, charts, and key takeaways
- `Hospitals_Readmissions_Reduction` — raw/cleaned dataset
- `Hospital_Size`, `STATE_DISCHARGE`, `PERFORMANCE` — supporting pivot/summary tables

## Author
Omkar Gaikwad — Final-year ENTC, PICT Pune
