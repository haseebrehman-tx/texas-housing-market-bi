# Texas & DFW Housing Market Dashboard (Power BI)

An interactive Power BI dashboard tracking city-level home values, appreciation trends, and local price shifts across Texas and the Dallas–Fort Worth (DFW) metroplex using Zillow Home Value Index (ZHVI) data (2000–2026).

![Texas & DFW Housing Market Overview](images/page1_market_overview.png)

## What It Shows

* **Overall Market Snapshot:** Across 186 tracked cities, the typical home sits at **$451K**—down **-0.4% YoY** after the 2021–2022 surge, while still up **+16.2% over the past 5 years**.
* **Highest-Priced Cities:** Luxury enclaves lead DFW valuations by a wide gap, topped by **Westlake ($3.2M)**, **Highland Park ($3.0M)**, **Westover Hills ($2.6M)**, and **University Park ($2.5M)**.
* **Biggest 5-Year Gains:** **Highland Park (+65.1%)** and **University Park (+59.1%)** saw the strongest 5-year appreciation, followed by **Westover Hills (+42.4%)**, **Westlake (+37.9%)**, and **Southlake (+36.2%)**.
* **Uneven YoY Cooling:** Fast-growing northern suburbs like **Anna (-6.7% YoY)** and **Allen (-4.7% YoY)** saw sharper recent pullbacks, while smaller markets like **Annetta (+1.0%)** held steady.

## Dashboard Pages

1. **Texas & DFW Housing Market Overview:** Synced slicers for Metro, County, City, and Date paired with KPI cards, a city bubble map, and a monthly price trend line chart for the top 8 cities (or any selected cities).
2. **DFW City Rankings & Growth Leaders:** Top 15 bar charts for home value and 5-year growth, plus a searchable city summary table with conditional data bars and YoY growth indicators.

![DFW City Rankings & Growth Leaders](images/page2_city_rankings.png)

## How It Was Built

* **Power Query:** Filtered Zillow's national city dataset to Texas (`TX`), promoted headers, and unpivoted 300+ monthly date columns into a clean `Date` and `HomeValue` table. Added a `CityState` column categorized as `Place` for accurate map plotting.
* **DAX Measures:** Built dynamic calculations using `LASTDATE` and `DATEADD` to track `Latest Home Value`, `Prior Year Home Value`, `YoY Growth %`, and `5-Year Growth %` across any selected filter combination.

## Files in This Repo

* `texas_housing_market_bi.pbix` — Full Power BI Desktop file
* `texas_housing_dashboard.pdf` — Static PDF export of both pages
* `images/` — Dashboard screenshots

---

**Haseeb Rehman** · [GitHub](https://github.com/haseebrehman-tx)
```[cite: 1, 2]
