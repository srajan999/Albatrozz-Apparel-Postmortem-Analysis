# Albatrozz Apparel: Business Post-Mortem

**Why did revenue fall 22% in Year 2, and why is "we cut ad spend" only half the answer?**

A post-mortem of my own e-commerce apparel venture (Albatrozz Apparel, 2022 to 2024), built as a formula-driven Excel workbook with a short written case study.

> **Data note.** Formal Shopify and Meta Ads exports were not kept after the venture closed. The monthly figures are reconstructed from my own operating records and recollection, calibrated to totals I know (about two years active, 900 to 1,000 orders, an average order value of Rs. 500 to 1,000, Rs. 5,000 to 15,000 a month in ad spend, an expanding catalog). Treat absolute figures as directionally realistic. The patterns are the takeaway.

![Albatrozz performance dashboard (Excel)](images/dashboard.png)

## What the data shows

Year 1 is Mar 2022 to Feb 2023. Year 2 is Mar 2023 to Feb 2024.

| Metric | Year 1 | Year 2 | Change |
|---|---|---|---|
| Ad spend | Rs. 111,000 | Rs. 85,000 | -23.4% |
| Orders | 505 | 435 | -13.9% |
| Revenue | Rs. 385,200 | Rs. 299,650 | -22.2% |
| Weighted cost per new customer | Rs. 254 | Rs. 230 | -9.4% (better) |

- **The obvious explanation is incomplete.** Orders fell less than ad spend did, and acquisition cost per new customer improved. The ad engine was not the main problem.
- **Repeat purchases thinned out.** The monthly repeat purchase rate peaked at 20% (Feb to Mar 2023) and fell to 9% by Feb 2024.
- **The catalog kept growing over the same period,** from 12 active SKUs in Feb 2023 to a peak of 19. My hypothesis is that constant catalog change gave one-time buyers less reason to return. The data shows the two moving together in time. It does not prove cause.
- **Takeaway.** Two separate causes: a deliberate spend cut, and slower, structural erosion of repeat buying. Only the second was in my control to prevent.

Full write-up, including what I would do differently: [docs/Albatrozz_PostMortem_CaseStudy.docx](docs/Albatrozz_PostMortem_CaseStudy.docx).

## What is in this repository

| Path | Contents |
|---|---|
| [workbooks/Albatrozz_PostMortem_Analysis.xlsx](workbooks/Albatrozz_PostMortem_Analysis.xlsx) | The analysis workbook |
| [docs/Albatrozz_PostMortem_CaseStudy.docx](docs/Albatrozz_PostMortem_CaseStudy.docx) | Two-page case study |
| [images/](images/) | Screenshots of the dashboard and data tab |

### Workbook tabs

| Tab | Purpose |
|---|---|
| Read Me | Scope, data source and method |
| Data | Monthly inputs (blue cells), calculated metrics (formulas) and chart helper tables |
| Dashboard | 6 KPI cards and 9 charts: growth, efficiency, retention, seasonality |
| Insights & Recommendations | Root-cause analysis and recommendations |

Every KPI and chart on the Dashboard tab is formula-driven from the Data tab. Change a blue input cell and everything recalculates. Grey rows on the Data tab are helper calculations that feed the charts, so leave their formulas intact.

![Data tab](images/data-tab.png)

## Limits

- The figures are reconstructed, not exported from a source system.
- One venture, 24 months, a small number of orders each month. Percentages move a lot on small counts.
- The link between catalog growth and falling repeat rate is a hypothesis.

## Skills shown

Root-cause analysis, KPI design (CAC, repeat rate, ad spend as a share of revenue), formula-driven Excel modelling, dashboard design, writing up findings and limits.

*By Srajan Choudhary, Founder and Business Operations Lead of Albatrozz Apparel (2022 to 2024).*
