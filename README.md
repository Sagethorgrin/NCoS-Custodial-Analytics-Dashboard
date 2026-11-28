# Nigerian Correctional Service (NCoS) — Custodial Capacity & Inmate Analytics Dashboard

An interactive Microsoft Excel executive dashboard analyzing custodial facility capacity, inmate population trends, state-level overcrowding, and offence admissions across Nigeria's 36 states and the FCT (**2017 – Q2 2025**), backed by a comprehensive 14-point **Data Audit Log**.

![NCoS Custodial Analytics Dashboard](dashboard_preview.png)

---

## Project Overview
Custodial overcrowding and prolonged pre-trial detention remain critical operational challenges within Nigeria's criminal justice system. Using official multi-sheet statistical records from the National Bureau of Statistics (NBS) and Nigerian Correctional Service (NCoS), this project normalizes fragmented cross-tabbed tables into a structured relational model and interactive executive dashboard.

---

## Key Analytical Findings
* **National Overcrowding Pressure (Q2 2025):** Total standing inmate population reached **81,710** against an official custodial capacity of **65,035**, representing a **125.6%** national occupancy rate (**16,675** inmates above design capacity).
* **Pre-Trial Detention Dominance:** **65.8%** (**53,790** detainees) of the Q2 2025 custodial population were unsentenced (awaiting trial), serving as the primary driver of facility congestion.
* **Cumulative Multi-Year Footprint (2017–Q2 2025):** Across all nine tracked periods, cumulative recorded inmate counts totaled **662,123** against **535,349** capacity (**123.7%** weighted occupancy rate; **68.5%** unsentenced share).
* **State-Level Disparity:** High-density jurisdictions—led by **Oyo**, **Rivers**, **Delta**, **Ebonyi**, and **Lagos**—consistently operate above 200% design capacity, whereas several northern commands remain below official capacity thresholds.
* **Admissions & Sentencing Structure (2017–2024):** Remand/awaiting-trial intakes account for **810,648** cumulative admissions (the largest share of total intakes), while property offences (**Stealing: 380,235**, **Armed Robbery: 72,243**, **Robbery: 62,533**) lead cumulative offence admissions.

---

## Data Governance & Audit Highlights (`Data Audit Log`)
Before modeling, all 12 raw source tabs were audited against published totals and cross-sheet consistency rules without altering official NBS counts:
* **Schema & Naming Standardization:** Removed multi-row merged banners, blank spacer columns, and footer totals; standardized jurisdiction labels (`ABUJA(FCT)` $\rightarrow$ `FCT`, `AKWA-IBOM` $\rightarrow$ `AKWA IBOM`) and corrected offence typos (`Affray`, `Murder`, `Contempt of Court`).
* **Formula Restoration:** Resolved cascading `#REF!` errors in `Corr. CC. vs inmates Populatn` (`2017–2019`) by re-linking summary rows directly to state-level inmate ranges (`69,946` in 2017; `73,652` in 2018).
* **Cross-Table Integrity & Anomaly Documentation:** Preserved and documented published internal variances—including the `2015` state sum vs. grand total variance (`64,974` vs. `65,033`), `2013–2014` cross-sheet population differences, recycled monthly triplets in release/recidivism tables, and the September `2020` female release spike (`10,580`).
* **Time-Horizon Separation:** Explicitly separated `2017–2024` flow metrics (`2024 Total Admissions: 176,536`) from `2017–Q2 2025` standing custodial stock metrics.

*(Full 14-item documentation is available in the **`Data Audit Log`** worksheet inside the workbook.)*

---

## Excel Architecture & Technical Implementation
* **Relational Normalization (`NCoS_Master`):** Consolidated state-by-year capacity, inmate, and unsentenced records across 37 jurisdictions and 9 reporting periods into a structured 333-row Excel Table (`Calculations!A9:E342`).
* **Dynamic PivotTable Engine:** Built three backend PivotTables utilizing **Calculated Fields** (`=Inmates/Capacity` and `=Unsentenced/Inmates`) so occupancy and unsentenced percentages recalculate accurately across any slicer filter rather than summing pre-computed percentages.
* **Selective Slicer Connections:** Connected **Period** and **State** slicers strategically across KPI cards, trend lines, and ranking visuals to preserve the integrity of the **Top 10 Most Overcrowded States** filter.
* **Executive Visual Design:** Styled in an NCoS-inspired dark green (`#0B4F32`) and crest gold (`#C59B27`) palette on a neutral canvas (`#F1F5F3`).

---

## Repository Contents
* `NCoS_Custodial_Analytics_Dashboard.xlsx` — Complete Excel workbook containing `Dashboard`, `Calculations` (`NCoS_Master` & PivotTables), `Data Audit Log`, and all 12 cleaned NBS source sheets.
* `dashboard_preview.png` — Preview image of the interactive dashboard.

---

## How to Use
1. Download `NCoS_Custodial_Analytics_Dashboard.xlsx` and open it in Microsoft Excel (2016 or later / Microsoft 365).
2. Open the **`Dashboard`** tab and use the **Period** and **State** slicers to explore national trends or individual state commands.
3. Inspect the **`Calculations`** and **`Data Audit Log`** tabs for the underlying data model and audit documentation.
