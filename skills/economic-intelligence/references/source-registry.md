# Economic Intelligence — Source Registry

A curated starting registry, not a claim that every source contains every dataset. Verify current endpoints, definitions, dates and country coverage.

## Global macroeconomic and development data
- World Bank Data: https://data.worldbank.org/
- World Bank Indicators API: https://datahelpdesk.worldbank.org/knowledgebase/topics/125589-developer-information
- IMF Data: https://www.imf.org/en/Data
- IMF World Economic Outlook: https://www.imf.org/en/Publications/WEO
- IMF International Financial Statistics: https://data.imf.org/
- OECD Data Explorer: https://data-explorer.oecd.org/
- UN Data: https://data.un.org/
- UNCTADstat: https://unctadstat.unctad.org/
- WTO Statistics: https://stats.wto.org/
- ILOSTAT: https://ilostat.ilo.org/data/
- FAOSTAT: https://www.fao.org/faostat/
- BIS Statistics: https://www.bis.org/statistics/
- Asian Development Bank Data Library: https://data.adb.org/
- African Development Bank Data Portal: https://dataportal.opendataforafrica.org/
- European Central Bank Data Portal: https://data.ecb.europa.eu/

## Research and academic evidence
- NBER: https://www.nber.org/papers
- CEPR: https://cepr.org/publications
- World Bank Policy Research Working Papers: https://documents.worldbank.org/
- IMF Working Papers: https://www.imf.org/en/Publications/WP
- OECD publications: https://www.oecd.org/en/publications.html
- RePEc / IDEAS: https://ideas.repec.org/
- Google Scholar: https://scholar.google.com/ (discovery only; verify original publication)

Check date, methodology, sample, geography, peer-review status, conflicts of interest and replication. A working paper is not automatically consensus evidence.

## Country-level sources
For each country prioritize its national statistical office (CPI, GDP, labor, population, household statistics); central bank (policy rates, monetary aggregates, balance of payments, reserves, financial stability); finance ministry/treasury (budgets, debt, taxes, fiscal execution); customs authority (trade); securities regulator and official exchange (company disclosures and market rules); and sector regulators.

For Iran-specific work, identify the current primary source for each series (for example, Statistical Center of Iran, Central Bank of Iran, Ministry of Economic Affairs and Finance, Iran Customs Administration and relevant regulators). Check publication delays, methodology changes, multiple FX regimes, official vs market quotations, and preliminary vs revised data. Never silently select one FX rate when several apply.

## Market and company evidence
Prefer audited annual reports and regulatory filings, official company disclosures (check audit status), transparent exchange/customs/procurement data, industry associations with disclosed methodology, and reputable price-data providers with clear definitions/licensing. Cross-check interested-party claims.

## Source selection checklist
1. Publisher and exact dataset/report title.
2. URL or stable identifier.
3. Publication/update date.
4. Observation period and release vintage.
5. Country, sector, population and coverage.
6. Definition, unit, currency and seasonal adjustment.
7. Revisions, breaks, missing coverage and limitations.
8. Primary data, estimate, forecast or commentary.

Do not scrape, reproduce or redistribute restricted data contrary to source terms. Link to original material rather than copying large sections.

## Iran: exchange-rate and indicator verification checklist (v1.0.1)
Rate categories (record which one applies; never merge categories into one series without explaining why): official or administratively set; commercial or regulated market; exchange-center (including any official exchange platform); open (free) market; other transaction-specific rates (for example import, remittance or contract-specific).

For each quoted rate record: category; pair and unit (rial or toman per USD/EUR/etc.; 1 toman = 10 rials); date or observation period; source and its type; the transactions or context the rate represents, if known.

Primary-source starting points (verify current URLs; a site may be unreachable): Central Bank of Iran (cbi.ir) for official rates, policy rates and monetary statistics; Statistical Center of Iran (amar.org.ir) for CPI and inflation releases; any official exchange-center platform for exchange-center quotations. Market aggregators, news sites and crypto or price-tracker sites are secondary or market-quotation evidence.

Corroboration rule: a material official or regulated rate needs at least two independent credible sources. Independence means different underlying sources. Do not treat two websites reproducing the same underlying source as independent. If only one secondary source is found, label it "secondary-source reported", say independent confirmation was unavailable, and lower confidence.

Inflation figures: say whether the figure is point-to-point, annual-average or monthly, which Solar Hijri (and Gregorian) month it measures, and the release date; label forecasts (for example, IMF WEO) separately from official observations.

## Source verification record (template)
| Claim | Value and unit | Institution | Document / page title | Publication date | Observation period | Original opened? (yes/no) | Class (primary / corroborated / secondary / ...) | Limitation |
|---|---|---|---|---|---|---|---|---|
