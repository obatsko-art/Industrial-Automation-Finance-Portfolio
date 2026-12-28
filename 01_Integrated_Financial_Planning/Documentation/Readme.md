> **Fictional case study.** All names, figures and transactions are invented for educational purposes.

# Project 1 Source Pack: Mirdain Robotics Systems Ltd (fictional)

**Industrial Automation & Robotics Finance Portfolio | Project 1: Integrated Financial Planning Model**

## 1. Purpose

This pack holds the source data and documentation behind Project 1, the Integrated Financial Planning Model. It lets a reviewer see where every input comes from, what each line means, and what the data cannot be used for, without opening the model.

**Business question for Project 1:** Can management understand the 5-year financial outlook, funding needs and key sensitivities?

## 2. Contents

| File | Location | What it is |
| --- | --- | --- |
| `2. Mirdain_Historical_Dataset_FY2023_FY2025.xlsx` | `Assumptions/` | Fictional P&L, headcount, CAPEX, working capital, debt, cash and KPIs, FY2023 to FY2025 |
| `3. Assumptions_Register.xlsx` | `Assumptions/` | Forward assumptions (growth, margins, DSO/DPO/DIO, utilisation, timing), scenario levers and calibration |
| `4. Data_Dictionary.xlsx` | `Assumptions/` | Definition, unit, type and source for every data line; conventions; sources; limitations; upload manifest |
| `01_Company_Profile.md` | `Documentation/` | Company identity, size, customers, project lifecycle |
| `02_Business_Model_and_Revenue_Streams.md` | `Documentation/` | Revenue-stream definitions, margins and cost reconciliation |

The planning model that uses these files is `01_02_Mirdain_Planning_Model_v1_0.xlsx`. Its method is in `Documentation/Model_Methodology.pdf` and its results are in `CFO_Reporting/CFO_Summary.pdf`.

## 3. Company snapshot (FY2025)

| Metric | Value |
| --- | --- |
| Revenue | £9,000k (Projects 60%, Engineering 15%, Service 15%, Spares 10%) |
| Gross profit / margin | £2,430k / 27.0% |
| EBITDA / margin | £720k / 8.0% |
| Employees | 32 (20 engineers, 6 project managers, 3 finance/admin, 3 leadership) |
| Projects delivered | 12 at about £450k |
| Closing backlog | £4,600k |
| Net debt | about £192k |

## 4. Units and conventions

- Currency is GBP, in £000 unless a row says otherwise. Percentages are stored as fractions.
- Financial year assumed to end 31 December. FY2022 holds opening balances only.
- Engineering labour is direct cost (COGS). Project managers are overhead (OPEX).
- Revenue is recognised (cost-to-cost for projects), while cash follows billing milestones of 30/20/30/15/5%. Retention is 5% of project revenue, released after the 12-month warranty.
- Full list: `4. Data_Dictionary.xlsx`, tab *Units_Conventions*.

## 5. Sources

All data is fictional. FY2025 reconciles to the company profile and business model stream definitions. FY2023 and FY2024 are an invented back-cast. Public benchmarks (aggregator sites, one Singapore-listed peer) were used only to judge plausibility and are indicative. See tab *Sources*.

## 6. Assumptions

The historical dataset provides anchors (growth, margins, salary and overhead growth, days, CAPEX %, rates), copied into the *Historical_Anchors* tab of the data dictionary next to the FY2026 register value. `3. Assumptions_Register.xlsx` turns them into forward assumptions for FY2026 to FY2030, each with a basis, source and confidence rating:

- Growth by stream, stream margins and cost inflation
- DSO (52 days falling to 50), DPO (45) and DIO (15) targets, and deposit levels
- Engineering utilisation (78%) and day rate (£650), calibrated estimates because they are not in the dataset
- Share of equipment purchases in EUR, CHF or JPY (65%) and the share protected (40%), both estimates
- Service attach rate (50%), churn (8%) and installed-base value (£40m)
- Project timing curve (9 months), interest rates (term loan 6.5% fixed, revolving facility at Bank Rate plus 3.0 points), tax rate (25%) and dividend payout (35%)

Items with no source in the case are marked as estimates in the register (see its *Open_Items* and *Calibration* tabs).

## 7. Limitations

1. FY2023–24, balance-sheet items, debt, tax and dividends are invented, not observed.
2. The dataset has no full balance sheet; the opening balance sheet is built in the planning model.
3. The cash bridge is indicative (tax and interest paid equal the charge), not a statutory cash flow.
4. Company profile figures are rounded and differ slightly from exact values (EBITDA £720k vs "about £0.7m"), within stated tolerances.
5. Stream margins and cost splits are allocations chosen to reconcile to totals.
6. Benchmarks are indicative only.

Full list: tab *Limitations*.

## 8. Validation

The dataset's *Checks* sheet reconciles FY2025 to the company profile and business model and tests integrity across all years (COGS, revenue, gross profit, segment shares, debt, cash, backlog). Status: **all pass**. The assumptions register has its own *Checks* sheet, also **all pass**. The planning model adds 39 further checks, all passing in every scenario.

## 9. Where to find things in the repository

`01_Integrated_Financial_Planning/Assumptions/` holds the dataset, assumptions register and data dictionary. `01_Integrated_Financial_Planning/Documentation/` holds this README, the company profile, the business model document and the model methodology.

## 10. Next

The planning model in `01_02_Mirdain_Planning_Model_v1_0.xlsx` builds the five-year forecast, three statements and scenarios from these files. Its results are summarised in `CFO_Reporting/CFO_Summary.pdf`.
