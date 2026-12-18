# 50-State U.S. Forklift Electric vs. Propane Cost Index (2026)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25367755.svg)](https://doi.org/10.5281/zenodo.25367755)

Open-data CSV dataset benchmarking annual energy operating costs and simple CapEx payback for a single-shift 5,000 lb Class I electric forklift vs. a Class IV/V LP propane forklift across all 50 U.S. states and the District of Columbia.

- **Full Interactive Study & Methodology:** [PlantCapEx — 50-State U.S. Forklift Electric vs. Propane Cost Index](https://plantcapex.com/guides/state-forklift-electric-vs-propane-cost-index)
- **Interactive 5-Year TCO Calculator:** [PlantCapEx Forklift TCO Calculator](https://plantcapex.com/calculators/forklift-tco)
- **License:** Creative Commons Attribution 4.0 International (CC BY 4.0)

## Primary Federal Data Sources

1. **U.S. Energy Information Administration (EIA) Electric Power Monthly — Table 5.6.B:** September 2026 YTD vs. September 2025 YTD industrial electricity prices (`¢/kWh`) by state.
2. **U.S. EIA Weekly Heating Oil & Propane Update (December 7, 2026):** Delivered propane prices (`$/gal`) by state; PADD regional averages are used where EIA omits individual state rows (`propane_padd_estimate = true`).

## Modeling Assumptions

- **Duty Cycle:** 1,500 operating hours/year (single-shift 5,000 lb warehouse truck).
- **Class I Electric (80% charger efficiency):** `6.5 kWh/hr × 1,500 hrs = 9,750 kWh/year`.
- **Class IV/V LP Propane:** `1.42 gal/hr × 1,500 hrs = 2,130 gallons/year`.
- **Simple Energy-Only Payback:** Assumes a `$15,000` upfront CapEx premium for a lithium-ion electric forklift + charger over a comparable IC propane truck (excluding additional preventive maintenance savings).

## Key Findings (2026)

- **U.S. National Average Savings:** `$5,103/truck/year` (`$891/yr` electricity vs. `$5,994/yr` propane).
- **Fastest Payback States:** Florida (`$10,111/yr`, `1.5 yrs`), Connecticut (`$7,476/yr`, `2.0 yrs`), New Jersey (`$7,304/yr`, `2.1 yrs`), Delaware (`$7,296/yr`, `2.1 yrs`), and Alabama (`$7,158/yr`, `2.1 yrs`).
- **Narrowest Spread (Midwest PADD 2 Propane Hubs):** Iowa (`$3,025/yr`, `5.0 yrs`), Nebraska (`$3,057/yr`, `4.9 yrs`), North Dakota (`$3,152/yr`, `4.8 yrs`).
- **Steepest YoY Industrial Power Spikes:** Washington, D.C. (`+39.9%`), Ohio (`+25.2%`), Hawaii (`+21.9%`), Maryland (`+21.3%`), and Delaware (`+20.4%`).

## File Schema (`us-forklift-electric-vs-propane-2026.csv`)

| Column | Description |
| :--- | :--- |
| `state` | U.S. state or District of Columbia (51 rows) |
| `padd_region` | EIA PADD region (`PADD 1A`–`PADD 5`) |
| `industrial_kwh_2026_cents` | EIA Sep 2026 YTD industrial electricity rate (`¢/kWh`) |
| `industrial_kwh_2025_cents` | EIA Sep 2025 YTD industrial electricity rate (`¢/kWh`) |
| `yoy_electricity_change_pct` | Year-over-year industrial electricity % change |
| `propane_usd_per_gal` | EIA Dec 7, 2026 propane price (`$/gal`) |
| `propane_padd_estimate` | `true` if PADD regional average was used |
| `annual_electric_cost_usd` | Annual electricity cost (`9,750 kWh/yr`) |
| `annual_propane_cost_usd` | Annual propane cost (`2,130 gal/yr`) |
| `annual_savings_usd` | Annual energy savings (`annual_propane_cost_usd - annual_electric_cost_usd`) |
| `simple_payback_years` | Energy-only payback on `$15,000` electric CapEx delta |

## Citation

> PlantCapEx (2026). *50-State U.S. Forklift Electric vs. Propane Cost Index (EIA Sep/Dec 2026 Data)* [Data set]. Zenodo. https://doi.org/10.5281/zenodo.25367755 — Full study: https://plantcapex.com/guides/state-forklift-electric-vs-propane-cost-index
