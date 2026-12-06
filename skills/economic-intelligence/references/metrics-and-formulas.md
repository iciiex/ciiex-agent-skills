# Economic Intelligence — Metrics and Formula Library

Use definitions that match the business question and accounting boundary. State units, period, and numerator/denominator.

## Profitability and unit economics

- Revenue = units sold × realized net selling price, adjusted for returns, discounts, and relevant taxes.
- Contribution = revenue − variable costs.
- Contribution margin (%) = contribution / revenue × 100.
- Gross profit = revenue − cost of goods sold, using a stated COGS policy.
- Gross margin (%) = gross profit / revenue × 100.
- Operating profit = gross profit − operating expenses, subject to stated classification.
- Net profit = income after expenses, finance costs, and taxes under the stated accounting basis.
- Net margin (%) = net profit / revenue × 100.
- Unit contribution = net selling price per unit − variable cost per unit.
- Break-even units = fixed costs / unit contribution, when unit contribution is positive and assumptions are stable.
- Break-even revenue = fixed costs / contribution margin ratio.
- Markup (%) = profit / cost × 100. Do not confuse markup with margin.

## Return metrics

- ROI (%) = net benefit attributable to investment / investment cost × 100. Define both terms and period.
- ROIC = NOPAT / average invested capital, with explicit definitions.
- ROE = net income / average shareholders' equity.
- ROA = net income / average total assets.
- Simple payback = time until cumulative undiscounted net cash flow recovers initial investment.
- Discounted payback = time until cumulative discounted cash flow recovers initial investment.
- NPV = sum of each period cash flow discounted to the valuation date, including initial investment.
- IRR = discount rate at which NPV equals zero. Check cash-flow sign changes and possible multiple IRRs.
- Profitability index = present value of future cash inflows / initial investment, with timing convention stated.

## Cash flow and working capital

- Operating cash flow is not identical to accounting profit.
- Free cash flow to firm (FCFF) commonly = EBIT × (1 − tax rate) + depreciation/amortization − capex − increase in net working capital. Adjust for the specific accounting and tax context.
- Net working capital = operating current assets − operating current liabilities, using a defined scope.
- Cash conversion cycle = inventory days + receivable days − payable days.
- Receivable days = average trade receivables / credit sales × days in period.
- Inventory days = average inventory / cost of sales × days in period.
- Payable days = average trade payables / credit purchases × days in period.
- Debt-service coverage ratio (DSCR) = cash available for debt service / scheduled debt service. Define the numerator precisely.

## Inflation, real values, and currency

- Approximate real growth = nominal growth − inflation, for small rates; use exact ratio for precision.
- Exact real growth = (1 + nominal growth rate) / (1 + inflation rate) − 1.
- Real interest rate approximation = nominal interest rate − expected inflation; exact Fisher relation = (1 + nominal rate)/(1 + expected inflation) − 1.
- Currency conversion = source amount × documented exchange rate, with rate direction, source, date, and fee/spread stated.
- Do not compare cash flows in different currencies without an explicit FX assumption and consistent discount-rate basis.

## Contract and commercial economics

For each party, build period-by-period:
- contributions and timing;
- revenue allocation;
- allowable costs and cost caps;
- profit definition and waterfall;
- working-capital funding;
- tax and withholding;
- penalties, guarantees, and contingent liabilities;
- exit, termination, and settlement.

Compute each party's cash flow, peak cash exposure, payback, and return. Test ambiguous definitions (for example, whether overhead, financing cost, tax, freight, or related-party charges are deducted before profit sharing).

## Livestock and batch economics

- Average daily gain (ADG) = (final liveweight − initial liveweight) / elapsed days.
- Total weight gain = final liveweight − initial liveweight, adjusted for transfers and mortality when analysing a batch.
- Dry matter consumed = feed offered × dry-matter fraction − measured refusals, adjusted for wastage if known.
- DM FCR = total dry matter consumed / liveweight gain.
- Feed cost per kg gain = attributed feed cost / liveweight gain.
- Total cost per head = purchase cost + allocated operating costs + allocated overhead + financing cost, with components and allocation basis stated.
- Break-even sale price per kg = total attributable cost / expected sale liveweight, adjusted for sale deductions and fees.
- Batch profit = sale proceeds − purchase cost − attributable operating costs − sale/transport costs − financing costs − applicable taxes.
- Return on working capital = defined net profit / average working capital employed, over a stated cycle.
- Include deaths, culls, shrink, grading, commissions, and unsold inventory where applicable.

Never treat feed offered as feed consumed unless refusals and wastage are measured. Avoid double-counting costs already embedded in purchase price, feed price, or overhead allocations.

## Model cautions

- State whether values are before or after tax.
- State whether cash flows are nominal or real.
- Align discount rate with cash-flow currency, inflation basis, and risk.
- Avoid comparing annualized and whole-project returns without normalization.
- Do not annualize a short-period ROI mechanically when cash flows are irregular.
- Avoid IRR as the sole decision metric.
- Treat depreciation as non-cash in cash-flow models, while considering tax effects where applicable.
- Distinguish sunk costs from avoidable future costs in continue/stop decisions.
- Do not allocate fixed overhead to a marginal decision unless it is incremental or the decision requires full-cost pricing.
