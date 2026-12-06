# Economic Intelligence — Analysis Framework

## Decision brief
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

## Evidence ledger
| Input / claim | Value | Unit | Period | Geography | Classification | Source / owner | Date | Confidence / caveat |
|---|---:|---|---|---|---|---|---|---|
| Example: realized selling price | | | | | Primary-source verified / independently corroborated / secondary-source reported / user-provided / estimated / assumed / forecast | | | |

Keep source date separate from observation period. Preserve original currency and units. Record conversions. A figure is "primary-source verified" only if the original publisher's page or release was actually opened; otherwise label it secondary and lower the confidence.

## Assumption register
| ID | Assumption | Base | Downside | Upside | Rationale / evidence | Owner | Needs confirmation? |
|---|---|---:|---:|---:|---|---|---|

Do not bury assumptions in formulas. Make them visible and editable in workbooks.

## Business model map
1. Customer and problem.
2. Product/service and value proposition.
3. Pricing and revenue recognition.
4. Volume, capacity, utilization and seasonality.
5. Variable/direct costs.
6. Fixed/indirect costs.
7. Capex and asset life.
8. Working capital and collection/payment terms.
9. Tax, regulation and financing.
10. Risks, dependencies and terminal value.

## Project cash-flow model
Use monthly or annual periods consistently with project duration and cash-flow timing. Include revenue/savings, variable and fixed operating costs, EBITDA or contribution, taxes, change in working capital, capex, replacement capex, free cash flow, discount factor, present value, and cumulative cash flow.

State whether the model is unlevered or levered. Do not mix debt drawdowns/repayments into unlevered project cash flow. Keep financing analysis separate unless explicitly modelling equity cash flows.

## Scenario design
- **Downside:** adverse but plausible, not arbitrary catastrophe.
- **Base:** best-supported central assumptions.
- **Upside:** favorable but achievable.

Explain what changes and why. Keep correlated variables consistent: FX depreciation can affect import costs, inflation and selling prices with different lags; lower volume may reduce revenue while fixed costs remain; delays can raise capex/financing costs while postponing revenue.

## Sensitivity and thresholds
Identify variables with largest effect on NPV/profit/cash need; break-even price, volume, utilization, yield or FX; minimum margin/fee; maximum affordable capex/overrun; latest viable launch date; minimum collection rate or maximum receivable days.

Verification of each sensitivity result: changed input; unchanged inputs; formula; independent recalculation (not copied from an earlier table); comparison with the base case; whether the decision changes. For break-even results, substitute the answer back and confirm profit equals zero.

Use one-way sensitivity for clear variable effects and two-way tables where drivers interact. Use tornado charts only when the model supports them.

## Decision memo
**Decision:** proceed / proceed conditionally / renegotiate / defer / reject / insufficient evidence.

**Why:** 2–4 decisive factors.

**Economics:** value, cost, margin, cash need and return metrics with units and horizon.

**Conditions:** thresholds that must hold.

**Risks:** rank by likelihood, impact and controllability; do not invent probabilities.

**Next evidence:** smallest set of missing inputs that could change the decision.

## Confidence scale
- **High:** primary data, reconciled, appropriate model, limited material gaps.
- **Moderate:** credible data with estimates or unresolved but bounded gaps.
- **Low:** material inputs missing, proxy-heavy, weak source quality or high model uncertainty.
- **Not assessable:** insufficient evidence for a meaningful result.

Confidence describes evidence and model quality, not certainty about the future.
