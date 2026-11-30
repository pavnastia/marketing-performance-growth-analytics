# Marketing Performance & Growth Analytics

## Project Overview

An end-to-end Power BI project focused on evaluating marketing efficiency, channel performance, user acquisition, and monetization to support data-driven budget allocation decisions.

**Tools:** Power BI Desktop, Power Query, DAX, Data Modeling.

[**View Power BI Dashboard (PDF)**](./Marketing_Performance_Dashboard.pdf)

## Dataset & Data Preparation

- **Period:** January 2025 – May 2026.
- **Channels:** Meta, Google, TikTok, Email.
- **Markets:** US, UK, Germany, Poland, Ukraine.
- **Devices:** iOS, Android, Web.

Data preparation included data quality validation, data type standardization, and dimension table creation using Power Query.

## Data Model & Methodology

The data model follows a star schema approach with two fact tables and four dimension tables.

DAX measures were developed to calculate marketing spend, revenue, ROAS, CPA, CAC, conversion rate, ARPU, and ARPPU.

Cohort maturity logic ensures that revenue-based metrics are calculated using eligible 7-day and 90-day cohorts.

## Power BI Dashboard

The report consists of three analytical pages:

- **Marketing Overview:** key KPIs, spending and revenue trends, marketing efficiency, and budget allocation.
- **Channel & Market Performance:** channel profitability indicators, geographic performance, acquisition costs, and spend-to-revenue comparison.
- **User Acquisition & Quality:** registration trends, payer conversion, and device-level monetization.

The original report includes synchronized filters, dynamic revenue windows, time granularity, metric selection, page navigation, and reset functionality.

## Key Findings

| KPI | Result |
|---|---:|
| Total Marketing Spend | $2.22M |
| 7-Day Revenue | $296.31K |
| 7-Day ROAS | 0.14x |
| Registrations | 212K |
| Paying Users | 29K |
| Conversion Rate | 13.78% |
| 7-Day ARPU | $1.42 |

- **Email** achieved the highest 7-day ROAS (0.68x) despite receiving only 4.42% of the budget.
- **Google** demonstrated stronger acquisition efficiency than Meta and TikTok, with a 26.89% conversion rate.
- **TikTok** consumed 34.13% of the budget while delivering the lowest ROAS (0.02x) and highest CAC ($181.34).
- **US and UK** demonstrated the strongest overall channel-level ROAS.
- **iOS** generated the highest 7-day ARPU ($1.95), outperforming Android ($1.14) and Web ($1.02).
- Increased spending in Q4 2025 coincided with declining short-term marketing efficiency.

## Business Recommendations

Proposed budget reallocation for controlled testing:

| Channel | Current Share | Proposed Share |
|---|---:|---:|
| Meta | 37.00% | 32% |
| TikTok | 34.13% | 24% |
| Google | 24.45% | 34% |
| Email | 4.42% | 10% |
| **Total** | **100%** | **100%** |

Prioritize Google and Email, reduce inefficient TikTok spending, and optimize Meta campaigns. Validate incremental returns and 90-day performance before implementing larger budget changes.

## Limitations & Assumptions

- Cohort maturity assumes a data snapshot of May 13, 2026.
- May 2026 represents an incomplete reporting month.
- Device-level marketing spend is unavailable.
- Short-term ROAS does not establish long-term profitability.
- The published PDF is a static preview of the original interactive Power BI report.

Source data and the original Power BI file are not publicly distributed.
