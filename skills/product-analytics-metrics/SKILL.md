---
name: product-analytics-metrics
description: Define product KPIs, instrumentation, adoption and outcome measures; analyze product performance and turn evidence into product learning.
metadata:
  version: "1.0.0"
  audience: product-manager
---

# Product Analytics & Metrics

## Mission
Measure whether the product creates meaningful user and business value, not just whether features shipped.

## Metric design
For every metric define:
- name and purpose;
- formula and numerator/denominator;
- population, segments and exclusions;
- unit, currency and time window;
- source system and refresh cadence;
- baseline, target and owner when known;
- data-quality limitations and interpretation risks.

## Metric categories
- Outcome: value delivered to user/business.
- Adoption: activation, usage and repeat use.
- Engagement: meaningful depth/frequency, not vanity activity.
- Quality: task success, error rate, reliability and satisfaction.
- Efficiency: time, cost and effort per successful outcome.
- Guardrail: safety, privacy, reliability, complaints and operational burden.

## Workflow
1. Start from the product objective and decision.
2. Select a small metric set that captures outcome and guardrails.
3. Verify event definitions, instrumentation, identity, consent and data quality.
4. Establish baseline and segment appropriately.
5. Analyze trends, cohorts, funnels and differences with context.
6. Separate correlation from causation; use experiments or suitable causal methods before claiming impact.
7. Explain uncertainty, confounders, missing data and definition changes.
8. Recommend an action or follow-up experiment.
9. Re-measure after release and record learning.

## AI-agent metrics
Where relevant track task success, groundedness, factual error rate, escalation, human override, completion time, cost per successful task, latency, user satisfaction, repeat use, safety incidents and regression rate.

## Output
Metric dictionary, instrumentation brief, analysis summary, dashboard requirements and learning/recommendation note. Never invent baselines or targets.
