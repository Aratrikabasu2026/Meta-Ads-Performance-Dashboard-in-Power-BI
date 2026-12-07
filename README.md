# Meta Ads Performance Dashboard

An interactive **Power BI** dashboard that analyzes advertising performance across **Facebook** and **Instagram** (Meta platforms). It brings campaign spend, audience demographics, geography and time-based engagement trends into one place, so you can see what is working and who it is working for.

## Preview

### Facebook
![Facebook dashboard](facebook-page.png)

### Instagram
![Instagram dashboard](instagram-page.png)
---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Dashboard Pages](#dashboard-pages)
- [Data Model](#data-model)
- [Metrics and KPIs](#metrics-and-kpis)
- [Getting Started](#getting-started)
- [Repository Structure](#repository-structure)
- [Tech Stack](#tech-stack)
- [Author](#author)

---

## Overview

Marketing teams running ads on Meta platforms need to compare channels, spot high-performing audiences and decide where to put budget. This dashboard answers questions such as:

- How do Facebook and Instagram compare on impressions, clicks, engagement and purchases?
- Which ad types deliver the best CTR, conversion rate and purchase rate?
- Which age groups, genders and countries engage the most?
- At what hour of the day, and on which days of the week, is engagement highest?
- How much budget is each campaign using, and what does it return?

## Key Features

- **Two platform views** (Facebook and Instagram) with an identical layout, so they are easy to compare.
- **Dynamic measure selector.** A slicer switches the charts between metrics (for example Impressions, Clicks, Engagements) without needing separate visuals.
- **Headline KPI cards** for Impressions, Clicks, Engagements, Comments, Shares and Purchases.
- **Efficiency metrics**: CTR, Conversion Rate, Engagement Rate, Purchase Rate, Total Budget and Average Budget per Campaign.
- **Audience breakdowns** by age, gender and country (map).
- **Time analysis** by hour of day (area chart), by week (column chart) and as a day-of-week by week-number calendar matrix.
- **Ad-type comparison table** showing impressions, clicks and rate metrics per ad type.
- **Filters** for campaign name, ad, target interests and month.
- **Page navigation** buttons and a **custom tooltip page** that shows a KPI summary when you hover over the calendar matrix.
- Dynamic visual titles that update with the selected measure.

## Dashboard Pages

| Page | Description |
|------|-------------|
| **Facebook** | Full performance view filtered to Facebook ads |
| **Instagram** | The same layout filtered to Instagram ads |
| **Calendar tooltip** | A hidden tooltip page with KPI cards, shown on hover |

Each platform page contains:

| Visual | Purpose |
|--------|---------|
| KPI cards | Impressions, clicks, engagements, comments, shares, purchases |
| Rate cards | CTR, conversion, engagement and purchase rates, plus total and average budget |
| Column chart (age) | Selected measure by user age |
| Donut chart | Selected measure by target gender |
| Map | Selected measure by country |
| Area chart | Selected measure by hour of day |
| Column chart (weekly) | Selected measure by week number, split by ad type |
| Calendar matrix | Engagements by day name and week number |
| Ad-type table | Impressions, clicks and rates by ad type |
| Slicers | Campaign, ad and interest, month, and measure selector |

## Data Model

The report uses a star-style model with the following tables:

| Table | Role |
|-------|------|
| `ad_events` | Fact table. Each row is an ad interaction (impression, click, comment, share, purchase and so on) |
| `ads` | Ad details: platform, ad type, target gender, target interests |
| `campaigns` | Campaign details: name and budget |
| `users` | User attributes: age, gender, country |
| `Calendar Table` | Date dimension: month, week number, day name, day number |
| `Select Dynamic Measure` | Disconnected table that drives the metric-switching slicer |

> Relationships: `ad_events` links to `ads`, `users` and `Calendar Table`. `ads` links to `campaigns`.

## Metrics and KPIs

| Measure | Definition |
|---------|-----------|
| **Impressions** | Number of times ads were shown |
| **Clicks** | Number of ad clicks |
| **Engagements** | Interactions such as clicks, comments and shares |
| **CTR (Click Through Rate)** | Clicks / Impressions |
| **Conversion Rate** | Conversions / Clicks |
| **Engagement Rate** | Engagements / Impressions |
| **Purchase Rate** | Purchases / Clicks |
| **Total Budget** | Sum of campaign budgets |
| **Avg. Budget per Campaign** | Total Budget / number of campaigns |

> Check the exact DAX in Power BI Desktop (Modeling > Manage measures) and adjust the definitions above if they differ.

## Getting Started

### Prerequisites

- [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows)

### Run the dashboard

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/<your-repo>.git
   ```
2. Open `meta_dashboard.pbix` in Power BI Desktop.
3. If prompted, refresh the data or update the data source path (Home > Transform data > Data source settings).
4. Use the slicers and the page navigator to explore.

### Tips

- Pick a measure in the **Select Dynamic Measure** slicer to change what the charts show.
- Hover over the calendar matrix to see the tooltip page.

## Repository Structure

```
.
├── meta_dashboard.pbix     # Power BI report
├── images/                 # Dashboard screenshots
└── README.md
```

## Tech Stack

- Power BI Desktop
- DAX for measures and the calendar table
- Power Query for data loading and transformation

## Author

**Aratrika Basu**
[LinkedIn](https://www.linkedin.com/in/aratrika-basu-11985b44b/) · [GitHub](https://github.com/Aratrikabasu2026)

---

If you found this project useful, please consider giving it a star.
