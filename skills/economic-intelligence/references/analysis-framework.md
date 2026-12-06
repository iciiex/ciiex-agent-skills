# Economic Intelligence — Analysis Framework

This reference provides reusable structures for economic research and decision support. It supplements, and does not replace, the main SKILL.md.

## 1. Decision brief

Capture:
- Decision to make:
- Decision owner:
- Alternatives:
- Geography / market:
- Analysis date:
- Forecast horizon:
- Currency and price basis:
- Constraints:
- Cost of delay or error:
- Required confidence:

## 2. Evidence ledger

| Input / claim | Value | Unit | Period | Geography | Classification | Source / owner | Date | Confidence / caveat |
|---|---:|---|---|---|---|---|---|---|
| Example: average selling price |  |  |  |  | Verified / user input / estimate / assumption / forecast |  |  |  |

Keep source date separate from observation period. Preserve original currency and units. Record conversions rather than replacing source values.

## 3. Assumption register

| ID | Assumption | Base | Downside | Upside | Rationale / evidence | Owner | Needs confirmation? |
|---|---|---:|---:|---:|---|---|---|

Do not bury assumptions in formulas. Make them editable and visible in any workbook.

## 4. Business model map

Map:
1. Customer and problem.
2. Product/service and value proposition.
3. Pricing and revenue recognition.
4. Volume, capacity, utilization, and seasonality.
5. Variable/direct costs.
6. Fixed/indirect costs.
7. Capex and asset life.
8. Working capital and collection/payment terms.
9. Tax, regulation, and financing.
10. Risks, dependencies, and exit/terminal value.

## 5. Project cash-flow model

Recommended period columns: month or year, consistent with project duration and cash-flow timing.

Rows:
- Revenue / operating savings
- Variable operating costs
- Fixed operating costs
- EBITDA or operating contribution
- Taxes (state tax basis and assumptions)
- Change in working capital
- Capital expenditure
- Replacement / maintenance capex
- Free cash flow
- Discount factor
- Present value of cash flow
- Cumulative cash flow

State whether the model is unlevered or levered. Do not mix debt drawdowns and repayments into unlevered project cash flow. Keep financing analysis separate unless explicitly modelling equity cash flows.

## 6. Scenario design

Use a coherent set of internally consistent scenarios:
- **Downside:** adverse but plausible conditions, not an arbitrary catastrophe.
- **Base:** best-supported central assumptions.
- **Upside:** favorable but achievable conditions.

For each scenario state what changes and why. Avoid changing every input independently if variables are correlated. Examples:
- FX depreciation may affect import costs, inflation, and selling prices with different lags.
- Lower volume may reduce revenue while fixed costs remain.
- Project delays may increase capex and financing costs while postponing revenue.
- Higher feed prices may coincide with higher livestock sale prices, so model both sides rather than only one.

## 7. Sensitivity and thresholds

Identify:
- variables with the largest effect on NPV / profit / cash requirement;
- break-even price, volume, utilization, yield, or exchange rate;
- minimum gross margin or fee required;
- maximum affordable capex or cost overrun;
- latest viable launch or completion date;
- minimum collection rate or maximum receivable days.

Use one-way sensitivity for clear variable effects and two-way tables where two drivers interact. Use tornado charts only when the underlying model supports them.

## 8. Decision memo

**Decision:** Proceed / proceed conditionally / renegotiate / defer / reject / insufficient evidence.

**Why:** State the 2–4 decisive factors.

**Economics:** Show key value, cost, margin, cash need, and return metrics with units and horizon.

**Conditions:** State thresholds or conditions that must hold.

**Risks:** Rank by likelihood, impact, and controllability; do not invent probabilities.

**Next evidence:** Identify the smallest set of missing inputs that could change the decision.

## 9. Confidence scale

- **High:** primary data, reconciled, appropriate model, limited material gaps.
- **Moderate:** credible data with some estimates or unresolved but bounded gaps.
- **Low:** material inputs missing, proxy-heavy, weak source quality, or high model uncertainty.
- **Not assessable:** insufficient evidence to calculate a meaningful result.

Confidence describes the evidence and model, not certainty about the future.
