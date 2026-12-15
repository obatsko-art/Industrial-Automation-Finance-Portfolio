> **Fictional case study.** All names, figures and transactions are invented for educational purposes.

# Assumptions

Source data and planning assumptions behind the [Integrated Financial Planning Model](../README.md) for Mirdain Robotics Systems Ltd (fictional). Open these files to see where every input comes from, what each line means and what the data cannot be used for, without opening the model.

## Files

| File | What it holds |
|---|---|
| `Mirdain_Historical_Dataset_FY2023_FY2025.xlsx` | Fictional history: P&L, revenue and cost by stream, headcount, CAPEX, working capital, debt, cash and KPIs, with a Ratios tab and reconciliation checks |
| `Assumptions_Register.xlsx` | Base-case assumptions for FY2026 to FY2030, each with history, rationale, source, confidence and owner, plus scenario levers and a sense-check P&L |
| `Data_Dictionary.xlsx` | Definition, unit, type and source for every data line (212 lines), plus conventions, sources, limitations and a file manifest |

## How the files fit together

```
Historical dataset  →  Assumptions register  →  Planning model (Assumptions sheet)
(FY2023–FY2025)        (FY2026–FY2030)           ../Excel/Mirdain_Planning_Model_v1_0.xlsx
```

The dataset gives the historical anchors (growth, margins, days, CAPEX %, rates). The register turns them into forward assumptions. The planning model reads the register values and applies the scenario levers on top. The data dictionary documents the dataset.

## What is inside each workbook

| Workbook | Sheets |
|---|---|
| Historical dataset | README, PL_Summary, PL_Streams, Headcount, Capex, Working_Capital, Debt, Cash_NetDebt, Operating_KPIs, Ratios, Checks |
| Assumptions register | README, Register, Scenarios, Implied_Outlook, Calibration, Project_Timing, Open_Items, Checks |
| Data dictionary | Cover, Data_Dictionary, Units_Conventions, Sources, Historical_Anchors, Limitations, File_Manifest |

## FY2025 snapshot (the reconciled base year)

| Metric | Value |
|---|---|
| Revenue | £9,000k (Projects 60%, Engineering 15%, Service 15%, Spares 10%) |
| Gross profit / margin | £2,430k / 27.0% |
| EBITDA / margin | £720k / 8.0% |
| Employees | 32 (20 engineers, 6 project managers, 3 finance and admin, 3 leadership) |
| Projects delivered | 12 at about £450k |
| Closing backlog | £4,600k |
| Net debt | about £192k |

FY2025 reconciles to the company profile and business model documents in `../Documentation/`. The Checks sheet in each workbook tests this and reads ALL PASS.

## Conventions

- Currency is GBP, in £000 unless a row says otherwise. Percentages are stored as fractions (0.25 shows as 25%).
- The financial year ends 31 December. The FY2022 column holds opening balances only.
- Colour code: blue text is a hard-coded input, black is a formula, green is a link to another sheet, yellow fill marks a key assumption to review.
- Each register assumption has an ID (for example G01 projects delivered, M01 projects gross margin, W01 DSO, X01 FX share) that the planning model uses to find it.

## Key estimates to be aware of

Some assumptions are not in the source documents. They are estimates chosen so that FY2025 reconciles, and the register marks them as such.

| Assumption | Value |
|---|---|
| Service attach rate | 50% |
| Service contract churn | 8% a year |
| Engineer utilisation | 78% |
| Engineering day rate | £650 |
| Installed base value | £40m, 10-year life |
| Share of equipment purchases in EUR, CHF or JPY | 65% |
| Share of that exposure protected | 40% |

## Limitations

- FY2023 and FY2024, balance-sheet items, debt, tax and dividends are invented, not observed data.
- The dataset has no full balance sheet. The opening balance sheet is built in the planning model.
- The cash bridge is indicative, not a statutory cash flow.
- Stream margins and cost splits are allocations that reconcile to totals.
- Benchmarks come from aggregator sites and one Singapore-listed peer, and are indicative only.

The full list is in the Limitations tab of `Data_Dictionary.xlsx`.
