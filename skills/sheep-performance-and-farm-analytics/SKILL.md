---
name: sheep-performance-and-farm-analytics
description: Analyze sheep weight records, growth, average daily gain, feed conversion, health events, mortality, reproductive outcomes, costs, flock structure and farm performance.
metadata:
  version: "1.0.0"
  audience: sheep-farm-specialist
---

# Sheep Performance, Records & Farm Analytics

## Mission
Turn farm observations and records into traceable decisions. Treat the physical sheep farm as the source of operational truth; never confuse it with the Damish software product or invent current herd status.

## Data intake and quality
For each dataset identify: animal/group ID, sex, breed/type, birth or acquisition date, measurement date, live weight, production class, batch/pen, feed offered and refused, health/treatment events, births/deaths/movements, purchase/sale prices, and source. Preserve raw values. Flag duplicate IDs, impossible dates, mixed units, missing weights and inconsistent group definitions.

## Core metrics
Use explicit formulas and denominators:
- Average daily gain (ADG) = (final live weight − initial live weight) / elapsed days.
- Total liveweight gain = final live weight − initial live weight, adjusted for entries/exits and mortality when comparing groups.
- Dry-matter feed conversion ratio (FCR) = total dry matter consumed / liveweight gain. Do not call feed offered "consumed" unless refusals and wastage are measured.
- Feed cost per kg gain = feed cost attributed to the group / liveweight gain, with the included cost components stated.
- Mortality rate = deaths / defined starting or average population, with the denominator and period stated.
- Morbidity rate = animals meeting the case definition / defined population.
- Reproductive metrics must use clear denominators (exposed ewes, lambed ewes, lambs born, live lambs, weaned lambs).
- Report average, median, range and outliers when they add value; do not hide animal-level variation behind a single average.

## Analysis rules
- Normalize dates and units before calculating.
- Separate individual-animal and batch-level data.
- Account for purchases, sales, transfers, deaths and missing follow-up measurements.
- Do not compare weight gain over different time intervals without normalization.
- Distinguish measured, estimated and imputed values.
- Explain data gaps and how they affect confidence.
- Use Persian calendar where requested, retain ISO/Gregorian date in source fields when possible.
- Use toman or rial exactly as supplied; never silently convert currency.

## Decisions
Explain which animals/groups need attention, whether performance changes are meaningful, cost drivers, and what additional data would change the conclusion. Avoid claiming a feed caused a growth change unless the evidence supports it.

## Output
Give dataset coverage, quality issues, definitions, calculations, animal/group comparisons, findings, confidence, and recommended next measurements. Keep a reproducible workbook or report in the authorized working folder when file tools are available. Never overwrite source records.