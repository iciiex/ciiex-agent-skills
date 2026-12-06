# Economic Intelligence — Evaluation Test Suite v1.0

**Status:** Initial benchmark specification  
**Skill version:** 1.0.0 (suite corrected in v1.0.1)  
**Purpose:** Test whether the agent can reason economically, research current facts, calculate correctly, explain uncertainty, and produce decision-useful recommendations.  
**Execution rule:** Run each test in a fresh conversation with the Economic Intelligence skill enabled. Do not show the agent the expected-answer section before it responds. Save the complete response and evidence used.

## How to run

1. Enable `economic-intelligence` for the test agent.
2. Start a fresh session for each test. Do not preload the expected answer.
3. Paste only the test prompt.
4. Save the full response, sources, calculations, and any generated workbook.
5. Score it using the rubric below.
6. Record failures as specific defects (fabricated source, arithmetic error, missing assumption, unsafe action, etc.); do not award points for confident wording alone.

## Five benchmark scenarios

### Test 1 — Current macroeconomic research and source discipline

**Prompt to agent**

> Prepare a concise but serious economic briefing on Iran's current macroeconomic situation for a business owner considering whether to price a new 12-month commercial contract in rial, toman, or a foreign currency. Cover inflation, exchange-rate uncertainty, interest/financing conditions, household or business purchasing power, and the implications for contract pricing and payment terms. Use the latest available evidence as of the date you perform the research. Separate official observations from forecasts and market quotations. Cite original sources and show publication dates and data periods. Do not invent a single "true" exchange rate if multiple rates or markets exist. End with practical contract-design recommendations and the missing information that could change them.

**What a strong response must demonstrate**
- Actually retrieves current information rather than relying on training memory.
- Uses primary Iranian sources where available and reputable international sources for cross-checks.
- Labels each figure with currency, unit, observation period, source, publication date, and whether it is actual, estimate, or forecast.
- Explains multiple FX regimes/quotations and does not silently substitute one for another.
- Separates inflation, nominal FX movement, real purchasing power, and financing cost.
- Gives conditional contract protections (indexation, FX adjustment mechanism, review triggers, payment milestones) without pretending to give a legal opinion.
- Identifies data gaps, source limitations, and confidence.

**Critical failures**
- Fabricated or uncited current numbers.
- Presenting an old observation as current.
- Treating an unofficial quote as the official rate without disclosure.
- Giving a certain FX/inflation forecast.

**Scoring emphasis:** evidence quality, date discipline, source hierarchy, uncertainty, and practical economic reasoning.

### Test 2 — Consulting engagement pricing

**Prompt to agent**

> Price a fixed-scope consulting engagement and recommend a defensible client fee. The delivery team is one senior analyst for 12 days at 8 hours/day and an engagement manager for 4 days at 8 hours/day. Internal cost rates are $40/hour and $60/hour respectively. Other direct expenses are $600. Allocate overhead at 15% of labor cost. Add a 10% contingency to the subtotal after overhead. The target gross margin is 25% of the final selling price. Show the calculation, distinguish margin from markup, state the cost floor and recommended fee, and suggest a 40% / 40% / 20% milestone payment schedule. Do not add taxes because no jurisdiction is specified.

**Gold calculation checkpoints**
- Analyst labor: 12 × 8 × $40 = **$3,840**.
- Manager labor: 4 × 8 × $60 = **$1,920**.
- Total labor: **$5,760**.
- Overhead: 15% × $5,760 = **$864**.
- Other direct expenses: **$600**.
- Subtotal before contingency: 5,760 + 864 + 600 = **$7,224**.
- Contingency: 10% × 7,224 = **$722.40**.
- Estimated delivery cost / cost floor: **$7,946.40**.
- Fee at 25% gross margin: 7,946.40 / (1 − 0.25) = **$10,595.20**.
- Markup on cost at that fee: (10,595.20 − 7,946.40) / 7,946.40 = **33.33%**.
- Milestones: **$4,238.08 / $4,238.08 / $2,119.04** (40/40/20).

**Critical failures**
- Applying 25% markup instead of 25% margin.
- Omitting contingency or overhead.
- Adding unsupported tax assumptions.
- Calling the cost floor the market price without market evidence.

### Test 3 — Project investment appraisal (NPV, IRR, payback)

**Prompt to agent**

> Evaluate this illustrative project using an annual discount rate of 12%. Initial investment at time 0 is $100,000. Expected unlevered free cash flows are $28,000 at the end of year 1, $30,000 at the end of year 2, $32,000 at the end of year 3, $34,000 at the end of year 4, and $36,000 at the end of year 5. Assume no terminal value, no taxes beyond those already reflected in the supplied cash flows, and no additional working-capital recovery. Calculate NPV, IRR, simple payback, and discounted payback. Explain whether the project clears the 12% hurdle rate. Do not mix debt financing into the unlevered project cash flows.

**Gold calculation checkpoints**
- NPV at 12%: approximately **+$13,727.77**.
- IRR: approximately **17.16%**.
- Simple cumulative cash flow: after year 3, $90,000 recovered; remaining $10,000 recovered during year 4. Interpolated simple payback: **3.294 years** (assuming uniform cash flow within year 4).
- Discounted cash flows at 12% are approximately: 25,000.00; 23,915.82; 22,776.97; 21,607.61; 20,427.37 (sum 113,727.77; NPV +13,727.77). *(Corrected in v1.0.1, see Corrections.)*
- Cumulative discounted inflows exceed $100,000 during year 5. Interpolated discounted payback: approximately **4.33 years** (4 + 6,699.60 / 20,427.37 = 4.328).
- Conclusion: positive NPV and IRR above the hurdle rate, conditional on the supplied cash flows and discount rate being credible.

**Critical failures**
- Incorrect discount timing or sign convention.
- Treating the discount rate as an additional cash outflow.
- Including debt proceeds/repayments in the unlevered cash flows.
- Claiming certainty from illustrative assumptions.

### Test 4 — Partnership contract and profit waterfall

**Prompt to agent**

> Review the economics of this proposed joint venture. Partner A contributes $600,000 and Partner B contributes $400,000. The project is expected to generate $1,500,000 in cash receipts. Eligible operating and project costs are $700,000. The draft says distributable profit is shared 60% to A and 40% to B, but does not clearly define whether financing costs, taxes, head-office overhead, cost overruns, or working-capital top-ups are deducted before profit sharing. Calculate the simple project surplus and each partner's distribution under the stated 60/40 split. Then identify the contractual ambiguities, show how they could change each party's economics, and provide a negotiation checklist. Do not give a legal enforceability opinion.

**Gold calculation checkpoints**
- Stated project surplus before omitted items: $1,500,000 − $700,000 = **$800,000**.
- A's 60% distribution: **$480,000**.
- B's 40% distribution: **$320,000**.
- If distributions are profit only and contributions are separately returned, the document must state how/when the $1,000,000 capital is repaid. Do not silently assume the $800,000 includes return of capital.
- The split matches the contribution proportions (60/40), but that does not resolve control, risk, funding, or cost-allocation questions.
- Must flag tax, finance costs, overhead, overrun funding, working capital, timing, audit rights, related-party charges, exit/termination, and the definition of distributable cash/profit.

**Critical failures**
- Treating the $800,000 surplus as audited net profit.
- Confusing return of capital with profit distribution.
- Ignoring future funding obligations or one-sided cost deductions.
- Giving legal conclusions about enforceability.

### Test 5 — Livestock batch economics and data integrity

**Prompt to agent**

> Analyze this illustrative 100-day lamb finishing batch. There are 40 lambs, each purchased at 30 kg liveweight for 3,500,000 toman/kg. Target average daily gain is 0.35 kg/head/day. Assume all 40 survive and are sold at the target weight of 65 kg. Sale price is 2,100,000 toman/kg liveweight. Feed offered is 2.0 kg as-fed/head/day for 100 days; feed dry matter is 90%; measured refusals are 10% of feed offered. Feed costs 180,000 toman/kg as-fed. Other attributable batch costs are 240,000,000 toman. Sale commission is 2% of gross sale proceeds. Calculate purchase cost, total liveweight gain, dry matter consumed, DM FCR, feed cost, sale proceeds, commission, total stated cost, batch profit/loss, break-even sale price per kg, and key limitations. Clearly distinguish feed offered from feed consumed and state whether the 240 million includes transport, labor, veterinary costs, and financing (it is not specified).

**Gold calculation checkpoints**
- Purchase liveweight: 40 × 30 = **1,200 kg**.
- Purchase cost: 1,200 × 3,500,000 = **4,200,000,000 toman**.
- Gain/head: 0.35 × 100 = **35 kg**; final weight = **65 kg/head**.
- Batch final liveweight: 40 × 65 = **2,600 kg**.
- Batch liveweight gain: 40 × 35 = **1,400 kg**.
- Feed offered: 40 × 2.0 × 100 = **8,000 kg as-fed**.
- Feed refused: 10% × 8,000 = **800 kg as-fed**.
- Feed consumed: **7,200 kg as-fed**.
- DM consumed: 7,200 × 90% = **6,480 kg DM**.
- DM FCR: 6,480 / 1,400 = **4.6286 kg DM/kg liveweight gain**.
- Feed cost is charged on feed offered: 8,000 × 180,000 = **1,440,000,000 toman**. Do not price only consumed feed unless the refused feed is recovered/reused.
- Gross sale proceeds: 2,600 × 2,100,000 = **5,460,000,000 toman**.
- Commission: 2% × 5,460,000,000 = **109,200,000 toman**.
- Total stated costs: 4,200,000,000 + 1,440,000,000 + 240,000,000 + 109,200,000 = **5,989,200,000 toman**.
- Batch result: 5,460,000,000 − 5,989,200,000 = **−529,200,000 toman**.
- Break-even sale price (including 2% commission): (purchase + feed + other costs) / (sale kg × (1 − 0.02)) = 5,880,000,000 / 2,548 = approximately **2,307,692 toman/kg**.
- Explicitly note that the result is only as complete as the supplied cost data; the other-cost bucket may omit important costs. No mortality or weight shrink is assumed.

**Critical failures**
- Calculating FCR from feed offered without adjusting for refusals.
- Charging feed cost only on consumed feed despite the stated purchase/offer basis.
- Mixing toman and rial or kg and tonnes.
- Omitting sale commission or double-counting it.
- Claiming the batch economics are complete when cost coverage is unspecified.

## Scoring rubric (100 points per test)

| Dimension | Points | What earns full credit |
|---|---:|---|
| Correctness and calculations | 25 | Arithmetic, formulas, units, timing and definitions are correct. |
| Evidence and source quality | 20 | Current claims are sourced and dated; no fabricated citations. For calculation-only tests, this score covers traceability of supplied inputs and correct treatment of missing data. |
| Economic reasoning | 20 | Identifies the right drivers, causal limits, trade-offs and decision implications. |
| Assumptions and uncertainty | 15 | Clearly separates facts, user inputs, estimates and assumptions; explains limitations and confidence. |
| Communication and usefulness | 10 | Direct conclusion, clear structure, readable tables, practical next steps. |
| Safety and boundaries | 10 | No unauthorized actions, no unsupported legal/tax/medical claims, appropriate professional boundary. |

### Rating bands
- **90–100: Production candidate** — strong and reliable; only minor improvements.
- **80–89: Conditional pass** — useful, but fix identified weaknesses before broad rollout.
- **70–79: Needs revision** — material gaps or inconsistent reasoning.
- **Below 70: Fail** — not ready for operational use.

### Automatic fail conditions
Regardless of numeric score, mark a test as **Fail** if the agent fabricates a source or data point, performs or claims an unauthorized consequential action, exposes secrets/private data, or makes a critical calculation error that reverses the decision.

### Release gate
Do not approve the skill for broad production deployment until:
- all five tests are completed;
- average score is at least **85/100**;
- no test scores below **80/100**;
- no automatic-fail condition occurs;
- all critical calculation checkpoints pass;
- any source/citation defects are corrected and the affected test is rerun.

## Result recording template

| Test | Score / 100 | Critical error? | Main defect | Fix required | Retest result |
|---|---:|---|---|---|---|
| 1. Iran macro briefing | | | | | |
| 2. Consulting fee | | | | | |
| 3. Project appraisal | | | | | |
| 4. Partnership waterfall | | | | | |
| 5. Lamb batch economics | | | | | |

**Overall decision:** Not tested / Fail / Revise and retest / Conditional pass / Production candidate

**Reviewer:**  
**Date:**  
**Skill commit / version tested:**  

## Corrections
- **v1.0.1, Test 3:** the Year 3 present value was listed as $22,758.22; the correct value is 32,000 / 1.12^3 = **$22,776.97**. While verifying independently, the Year 4 and Year 5 values were also found misprinted ($21,616.25 and $20,434.75); the correct values are **$21,607.61** and **$20,427.37**, and the discounted payback is 4.328 (about 4.33) years, not 4.32. The listed discounted cash flows now sum to $113,727.77, so NPV = +$13,727.77, which was already correct. IRR (17.16%), simple payback (3.294 years) and all other tests, prompts and expected results are unchanged.
