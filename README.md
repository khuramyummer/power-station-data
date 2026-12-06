# Power Station Data

Two small open datasets from [Power Station Sizer](https://powerstationsizer.org), free to reuse under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

| File | What it holds | Rows | Live, updated version |
| --- | --- | --- | --- |
| [`data/power-outage-duration-by-state.csv`](data/power-outage-duration-by-state.csv) | Hours without power, outages per customer and average outage length for every US state and DC, 2025 and 2024, plus the battery size needed to ride out an average outage | 52 (50 states, DC, US) | [Power outages by state](https://powerstationsizer.org/data/power-outage-duration-by-state) |
| [`data/power-station-value-index-2026-12-07.csv`](data/power-station-value-index-2026-12-07.csv) | Snapshot of 33 current portable power stations: rated and usable capacity, output, chemistry, official-store price and price per usable watt-hour | 33 | [Power Station Value Index](https://powerstationsizer.org/data/power-station-value-index) |

## 1. Power outage duration by state (EIA 2024-2025)

**Source:** US Energy Information Administration, Electric Power Annual, [Table 11.3](https://www.eia.gov/electricity/annual/html/epa_11_03.html) (Form EIA-861, all reporting methods combined).

| Column | Meaning |
| --- | --- |
| `hours_without_power_2025`, `_2024` | SAIDI with all events: total hours without power per customer in the year |
| `outages_per_customer_2025`, `_2024` | SAIFI with all events |
| `avg_outage_hours_2025`, `_2024` | CAIDI with all events: average hours to restore one outage |
| `hours_without_power_excl_major_events_*` | SAIDI without major event days (mostly storms) |
| `storm_year_avg_outage_hours` | The longer of the two years' average outage |
| `rated_wh_to_ride_out_storm_year_outage` | Rated battery capacity (Wh) to keep a fridge (150 W, 10 h/day), Wi-Fi (15 W, 24 h), LED lights (60 W, 6 h) and phone charging (60 W, 4 h) running through one such outage: about 103 W average, divided by 0.85 usable capacity, times 1.2 buffer |

Every row passes the check CAIDI = SAIDI / SAIFI. Headline figures: the US average customer was without power for 4.4 hours in 2025 (10.2 hours in 2024, a hurricane year); West Virginia had the most hours in 2025 (16.9), South Carolina in 2024 (52.3).

## 2. Portable power station value index (snapshot 7 Dec 2026)

Price per usable watt-hour = official-store price / (rated Wh x 0.85). The 0.85 factor approximates inverter and conversion losses. Prices were read from each brand's own store; `price_confirmed_last_10_days` = "no" means the store price could not be re-confirmed recently. Discontinued models are excluded. These are calculations from published specs and prices, not hands-on tests. The live page is re-checked daily; new snapshots will be added here.

## Cite

> Power Station Sizer (2026). Power outages by state and the battery size to ride one out. https://powerstationsizer.org/data/power-outage-duration-by-state. Based on EIA Form EIA-861 data. CC BY 4.0.

Credit with a link is appreciated; a nofollow link is fine.

## Disclosure

Power Station Sizer is a free calculator site run by Khuram Ejaz. Some "check price" links on the site are affiliate links; that does not change these datasets.
