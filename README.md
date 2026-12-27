# Dabur India × Hexagon Nutrition | Financial modelling and acquisition analysis

**Integrated three-statement forecast · 10-year DCF · Comparable companies · Buy-side M&A simulation**  
Gavidi Rajeswar · IIT Kharagpur · Valuation date 4 December 2026

[View the pitch deck](Dabur_Hexagon_Pitchbook.pdf) · [Download PowerPoint](Dabur_Hexagon_Pitchbook.pptx) · [Download the Excel model](https://github.com/Rajeswar06/Dabur-Hexagon-Acquisition-Analysis/raw/main/Dabur_Hexagon_Acquisition.xlsx) · [Read the two-page investment summary](Dabur_Hexagon_Acquisition.pdf)

## Would Dabur’s distribution network justify paying ₹62.25 per share?

I built a standalone financial model for Hexagon Nutrition, then estimated what Dabur would need to earn from owning it. The hypothetical offer covers 100% of Hexagon at the reference market price, with no control premium.

**My base-case recommendation is to test a distribution agreement before bidding.** An internally funded purchase raises first-year earnings per share by 0.27%, yet the expected cash flows leave Dabur ₹70.47 crore short of breaking even. The model puts the break-even bid at **₹56.53 per share** at the assumed closing date of 31 March 2027.

[![Transaction dashboard showing valuation benchmarks, incremental branded sales and the acquisition value gap](transaction-overview.png)](Dabur_Hexagon_Acquisition.pdf)

## 1. Building the standalone forecast

The 12-sheet workbook starts with FY23–FY26 financials and available H1 FY27 results. I built five years of linked income statements, balance sheets and cash flow statements for **FY27–FY31**. FY27 combines reported first-half results with a second-half estimate.

| Model component | How it works |
| --- | --- |
| Historical operating drivers | Calculate inventory, receivable and payable days, the cash conversion cycle, invested capital, ROIC and reinvestment rates. |
| Revenue and margins | Forecast premix formulations, branded nutrition and ESG & other revenue separately. Model raw material costs, manufacturing expenses, employee costs and SG&A to derive EBITDA. |
| Fixed assets and capacity | Separate maintenance and expansion spending. Assess how much volume existing facilities can absorb before requiring additional investment. Link capex and depreciation to net fixed assets. |
| Working capital | Translate operating days into inventory, receivables and payables. Changes in operating working capital flow through to cash generation. |
| Financing and equity | Link borrowings to interest expense, profit to reserves, and dividends and debt movements to financing cash flow. Use post-conversion shares for EPS. |
| Model checks | Reconcile closing cash and check that assets equal liabilities plus equity in each forecast year. |

### Why cash conversion matters

| Hexagon standalone · ₹ crore except margins and days | FY26 actual | FY27 estimate | FY31 estimate |
| --- | ---: | ---: | ---: |
| Revenue | 382.63 | 478.01 | 763.14 |
| EBITDA margin | 13.75% | 12.22% | 14.70% |
| Net profit | 37.94 | 40.75 | 81.64 |
| Operating cash flow | 6.23 | 17.76 | 79.61 |
| Operating working capital | 141.90 | 173.95 | 265.74 |
| Cash conversion cycle | 179 days | 179 days | 179 days |

The forecast illustrates a constraint on growth. Even with the same rounded cash cycle in FY26 and FY31, Hexagon needs about **₹124 crore more operating working capital** by FY31. That investment reduces the cash available to investors as sales grow.

## 2. Valuing Hexagon independently

I estimated the cost of equity using peer betas, target leverage and a size premium, then combined it with the after-tax cost of debt. The base-case weighted average cost of capital (WACC) is **11.62%**.

- **FY27–FY31** — Calculate free cash flow to the firm (FCFF) from after-tax operating profit, less net capital expenditure and incremental working capital. Only cash flows remaining after the valuation date enter present value.
- **FY32–FY36** — Extend the DCF by gradually reducing growth and the return on new investment. This stage uses operating drivers rather than a second set of full financial statements.
- **Terminal value** — Assume 5% perpetual growth and a return on new capital equal to WACC. This requires reinvesting about 43% of operating profit after tax. The workbook tests sensitivity to WACC and growth.

| Valuation benchmark | ₹ per share |
| --- | ---: |
| Standalone DCF on 4 December 2026 | 46.68 |
| Closest peers · EV/EBITDA | 52.33 |
| Reference market price | 62.25 |
| Closest peers · EV/revenue | 68.08 |

The revenue multiple supports a higher price than the earnings multiple. That difference matters because a buyer still has to convert additional sales into margins and cash flow. I used the market price as the acquisition hurdle and kept the standalone valuation independent.

## 3. Working backwards from the offer

I brought standalone equity value forward to the assumed closing date before comparing it with the purchase price. All amounts below are in ₹ crore at closing.

| Acquisition economics | Base case |
| --- | ---: |
| Offer above standalone equity value | 169.43 |
| Transaction fees | 1.91 |
| Present value of integration costs and net premix losses | 34.98 |
| **Gross benefits required to break even** | **206.32** |
| Present value of expected distribution benefits | 135.85 |
| **Acquisition NPV** | **−70.47** |

The model allows for lost premix customers, partial recovery, integration spending, expansion capex and working capital. It assigns no separate value to potential new Dabur products using Hexagon formulations.

**What would have to happen in pharmacies?** At 58,200 net new active pharmacies and ₹5,000 of monthly net sales per outlet, the rollout adds ₹349.20 crore in FY31. Breaking even requires ₹530.34 crore. That translates into either **₹7,594 per outlet per month** at the same reach or **88,390 outlets** at the same productivity.

## 4. Financing and downside tests

| Funding for purchase and fees | Illustrative first-year EPS change | Liquidity after stress, ₹ crore |
| --- | ---: | ---: |
| Internal funds | +0.27% | 1,350.21 |
| Equal mix of internal funds and debt | +0.01% | 1,733.75 |
| All debt | −0.26% | 2,117.29 |

The stress test assumes no new operating cash inflows and reserves funds for near-term commitments. Using more debt preserves liquidity but raises interest expense. The internal funding case leaves more earnings per share while still producing a negative acquisition NPV.

The largest upside comes from sustaining FY31 returns on new branded investment. Under that assumption, NPV rises to **+₹5.40 crore**. I would test repeat orders, outlet productivity and premix customer retention before relying on this outcome.

## Buy-side pitch deck

The [11-slide presentation](Dabur_Hexagon_Pitchbook.pdf) connects the standalone valuation to a bid decision. Slides 7–9 trace the gap between the offer and standalone value to the monthly sales each new pharmacy would need to generate. Slides 10–11 compare financing options and set out what a distribution pilot should test. The [editable PowerPoint](Dabur_Hexagon_Pitchbook.pptx) includes speaker notes and model references.

## Explore the Excel model

1. Change **Transaction Overview → E5** between Base, Bear and Bull. Review the bid ceiling and acquisition NPV.
2. Trace **Data sheet → Historical Operating Drivers → Assumptions → Financialstatement analysis** to follow the three statements. **Operating Trends** charts the results.
3. Review **WACC**, **DCF** and **Relative Valuation** for standalone value and sensitivity checks.
4. Follow **Acquisition Assumptions → Synergy Analysis → Deal Analysis** for the commercial assumptions, financing alternatives and decision.

The two-page summary and pitch deck use the base case as their starting point. The workbook draws on annual reports, interim financial results, investor presentations, management commentary and peer market data. Customer overlap, outlet sales and integration costs are analyst estimates. This independent student simulation does not represent an announced transaction or investment advice.

**Related project** · [HUL–GSKCH merger analysis](https://github.com/Rajeswar06/HUL-GSKCH-Merger-Analysis) examines a completed transaction using purchase accounting and post-merger results.
