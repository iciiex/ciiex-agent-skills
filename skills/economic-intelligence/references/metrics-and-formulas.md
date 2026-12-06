# Economic Intelligence — Metrics and Formula Library

State definitions, units, period, numerator and denominator. Match the accounting boundary to the decision.

## Profitability and unit economics
- Revenue = units sold × realized net selling price, adjusted for returns, discounts and relevant taxes.
- Contribution = revenue − variable costs.
- Contribution margin (%) = contribution / revenue × 100.
- Gross profit = revenue − cost of goods sold, using a stated COGS policy.
- Gross margin (%) = gross profit / revenue × 100.
- Operating profit = gross profit − operating expenses, subject to stated classification.
- Net profit = income after expenses, finance costs and taxes under the stated accounting basis.
- Net margin (%) = net profit / revenue × 100.
- Unit contribution = net selling price/unit − variable cost/unit.
- Break-even units = fixed costs / unit contribution, if unit contribution is positive and assumptions stable.
- Break-even revenue = fixed costs / contribution margin ratio.
- Markup (%) = profit / cost × 100. Do not confuse markup with margin.

## Return metrics
- ROI (%) = net benefit attributable to investment / investment cost × 100. Define both and the period.
- ROIC = NOPAT / average invested capital, with explicit definitions.
- ROE = net income / average shareholders' equity.
- ROA = net income / average total assets.
- Simple payback = time until cumulative undiscounted net cash flow recovers initial investment.
- Discounted payback = time until cumulative discounted cash flow recovers initial investment.
- NPV = sum of each period cash flow discounted to valuation date, including initial investment.
- IRR = discount rate at which NPV equals zero. Check cash-flow sign changes and multiple IRRs.
- Profitability index = PV of future cash inflows / initial investment, with timing convention stated.

## Cash flow and working capital
- FCFF commonly = EBIT × (1 − tax rate) + depreciation/amortization − capex − increase in net working capital. Adapt to accounting/tax context.
- Net working capital = operating current assets − operating current liabilities, with defined scope.
- Cash conversion cycle = inventory days + receivable days − payable days.
- Receivable days = average trade receivables / credit sales × days in period.
- Inventory days = average inventory / cost of sales × days in period.
- Payable days = average trade payables / credit purchases × days in period.
- DSCR = cash available for debt service / scheduled debt service. Define numerator.

## Inflation and currency
- Approximate real growth = nominal growth − inflation for small rates.
- Exact real growth = (1 + nominal growth rate) / (1 + inflation rate) − 1.
- Approximate real interest rate = nominal rate − expected inflation.
- Exact Fisher relation = (1 + nominal rate)/(1 + expected inflation) − 1.
- Currency conversion = source amount × documented exchange rate; state rate direction, source, date and fees/spread.
- Do not compare cash flows in different currencies without explicit FX assumptions and a consistent discount-rate basis.

## Contract economics
For each party and period model contributions/timing, revenue allocation, allowable costs/caps, profit waterfall, working-capital funding, taxes/withholding, penalties/guarantees/contingent liabilities, and exit/termination/settlement. Compute each party's cash flow, peak cash exposure, payback and return. Test ambiguous definitions (overhead, financing, tax, freight, related-party charges) before profit sharing.

## Livestock and batch economics
- ADG = (final liveweight − initial liveweight) / elapsed days.
- Total gain = final liveweight − initial liveweight, adjusted for transfers and mortality in batch comparisons.
- DM consumed = feed offered × dry-matter fraction − measured refusals, adjusted for wastage if known.
- DM FCR = total dry matter consumed / liveweight gain.
- Feed cost/kg gain = attributed feed cost / liveweight gain.
- Total cost/head = purchase cost + allocated operating costs + allocated overhead + financing cost; state components and allocation basis.
- Break-even sale price/kg = total attributable cost / expected sale liveweight, adjusted for deductions and fees.
- Batch profit = sale proceeds − purchase cost − attributable operating costs − sale/transport costs − financing costs − applicable taxes.
- Return on working capital = defined net profit / average working capital employed over a stated cycle.

Include deaths, culls, shrink, grading, commissions and unsold inventory. Never treat feed offered as feed consumed unless refusals/wastage are measured. Avoid double counting.

## Model cautions
- State before/after-tax and nominal/real basis.
- Align discount rate with cash-flow currency, inflation basis and risk.
- Do not compare annualized and whole-project returns without normalization.
- Do not annualize short-period ROI mechanically for irregular cash flows.
- Avoid IRR as sole decision metric.
- Depreciation is non-cash in cash-flow models, but tax effects may matter.
- Distinguish sunk costs from avoidable future costs in continue/stop decisions.
- Do not allocate fixed overhead to a marginal decision unless incremental or required for full-cost pricing.
