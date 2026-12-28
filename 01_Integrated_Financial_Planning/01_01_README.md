> **Fictional case study.** All names, figures and transactions are invented for educational purposes.

# 01. Integrated Financial Planning Model

**Mirdain Robotics Systems Ltd (fictional)** · UK industrial automation and robotics integrator · Planning Model v1.0 · 10 December 2026

## Business question

Can management understand the five-year financial outlook, funding needs and key sensitivities?

## Headline results (Base case, £000)

| | FY2025A | FY2026 | FY2027 | FY2028 | FY2029 | FY2030 |
|---|---|---|---|---|---|---|
| Revenue | 9,000 | 9,722 | 10,414 | 11,107 | 11,825 | 12,582 |
| EBITDA | 720 | 845 | 926 | 1,002 | 1,080 | 1,256 |
| EBITDA margin | 8.0% | 8.7% | 8.9% | 9.0% | 9.1% | 10.0% |
| Free cash flow | 317 | 414 | 511 | 562 | 590 | 703 |
| Closing cash | 208 | 243 | 455 | 700 | 1,056 | 1,482 |

- **Growth:** revenue rises from £9.0m to £12.6m by FY2030 (6.9% a year). A growing share of service, engineering and spares revenue lifts EBITDA margin from 8.0% to 10.0%.
- **Funding:** the company moves to net cash in FY2026, repays the term loan by FY2028 and ends FY2030 with £1,482k of cash.
- **Downside:** the revolving facility peaks at £285k (about 28% of the £1.0m limit) and liquidity never falls below £915k.
- **The constraint is profit, not funding.** In the Downside, EBITDA stays at roughly £432k to £480k a year because overheads keep growing while gross profit does not.
- **Biggest risks:** a permanently weaker pound (GBP 10% weaker) and a 2-point project margin slip each remove about £0.7m of five-year EBITDA. Slower collections tie up cash but do not change profit.

![Scenario comparison](Images/scenario_comparison.png)

### Scenario comparison

| | Base | Upside | Downside |
|---|---|---|---|
| Revenue, FY2030 (£000) | 12,582 | 14,076 | 10,526 |
| EBITDA, cumulative FY2026-30 (£000) | 5,110 | 6,917 | 2,309 |
| EBITDA margin, FY2030 | 10.0% | 12.3% | 4.5% |
| Free cash flow, cumulative (£000) | 2,781 | 4,102 | 603 |
| Peak facility drawing (£000) | 0 | 0 | 285 |

## What is in the model

- **13 sheets:** inputs (Cover, Control_Panel, Assumptions, Project_Timing, Historical_Data), calculations (Timeline, Revenue, COGS, OPEX_People, Capex_WC, Statements), scenario analysis (Summary_QA) and Checks.
- **Four revenue streams:** Robotics Systems Projects, Engineering & Integration, Service & Maintenance, Spare Parts, each with its own driver.
- **Three integrated statements:** income statement, cash flow and balance sheet, with debt schedule and credit metrics.
- **Three scenarios, ten levers:** Base, Upside and Downside, switched from one cell, plus one-at-a-time sensitivities (FX, DSO, utilisation, Bank Rate, execution margin).
- **39 automated checks**, all passing in all three scenarios. The balance sheet balances to zero in every year.
- **No circular references:** depreciation and facility interest are written in closed forms.

![CFO dashboard](Images/cfo_dashboard.png)

## How to use it

1. Open `01_Integrated_Financial_Planning/01_02_Mirdain_Planning_Model_v1_0.xlsx` (set Excel calculation to automatic).
2. Go to `Control_Panel` and set cell **C6** to **1** (Base), **2** (Upside) or **3** (Downside).
3. Every sheet and the live CFO summary update. Check the `Checks` sheet reads OK.
4. Set C6 back to 1 before saving.

Blue text is an input, black is a calculation and green is a link to another sheet. Full details are in the methodology.

## Folder guide

| Folder / file | What it is |
|---|---|
| `Excel/01_02_Mirdain_Planning_Model_v1_0.xlsx` | The integrated planning model |
| `CFO_Reporting/CFO_Summary.pdf` | Two-page results summary for management |
| `Documentation/Model_Methodology.pdf` | Architecture, method by sheet, controls, limitations, maintenance |
| `Assumptions/Mirdain_Historical_Dataset_FY2023_FY2025.xlsx` | Fictional history: P&L, headcount, CAPEX, working capital, debt, cash, KPIs |
| `Assumptions/Assumptions_Register.xlsx` | Forecast assumptions with basis and source |
| `Assumptions/Data_Dictionary.xlsx` | Definition, unit and source for every data line |
| `Documentation/01_Company_Profile.md` | Company identity, size, customers, project lifecycle |
| `Documentation/02_Business_Model_and_Revenue_Streams.md` | Revenue-stream definitions reconciled to the profile |
| `Documentation/Project1_Source_Pack_README.md` | Source pack index and data conventions |
| `Images/` | Screenshots used in this README |

## Limitations

- **Invented data.** FY2023-24, balance-sheet items, debt, tax and dividends are made up. FY2025 reconciles to the company profile.
- **Margin-led COGS.** Gross margin is the control total, so headcount and utilisation do not change profit. Testing hiring decisions needs hours-based costing (Project 2).
- **Flat levers.** Scenarios apply the same change to every forecast year, so they are smoother than a real cycle.
- **Annual model.** It cannot show intra-year funding peaks between supplier payments and customer milestones.

The full list is in section 8 of the methodology.

## Skills demonstrated

Driver-based forecasting · three-statement integration · working-capital and debt modelling · scenario and sensitivity analysis · model controls and auditability · FX and margin risk analysis · financial documentation

**Next:** [Project 2: Project Profitability](../02_Project_Profitability/) uses hours-based costing to analyse overruns.
