# NYC Green Taxi Trips | 2025 — Microsoft Fabric & Power BI Analytics

An end-to-end analytics project built on **Microsoft Fabric** using **2025 NYC TLC Green Taxi Trip Data** and the official **NYC Taxi Zone Lookup** table. The workflow organizes data across **Bronze, Silver, and Gold Lakehouse layers** using PySpark notebooks, enforces automated data quality rules, and delivers a 2-page interactive Power BI report analyzing demand trends, pricing dynamics, and inter-borough mobility.

---

## Architecture & Workflow

## Key Metrics & Analytical Insights

### Executive Summary (2025 Validated Dataset)
* **Total Trips:** `564,490` (`564.5K` selected from `591,484` raw records)
* **Total Revenue:** `$14.23M`
* **Average Fare:** `$17.95`
* **Median Trip Distance:** `2.07 miles`

### Page 1 — Overview
* **Seasonality:** Trip volume peaked in **May (52.3K trips)** and dipped in **February (43.8K trips)** and **August (44.8K trips)**.
* **Top Pickup Zones:** **East Harlem North (143K)** and **East Harlem South (89K)** dominate Green Taxi pickups, followed by **Central Park (27K)** and **Morningside Heights (26K)**.
* **Hourly Demand vs. Fare:** Trip volume builds steadily from 7 AM to an evening rush peak between 5 PM and 6 PM, whereas average fares spike during early morning hours (4 AM–5 AM, up to `$29.23`) due to longer-distance trips.
* **Monthly Fare Trends:** Average fare reached its annual high in **August (`$19.80`)** and **September (`$19.23`)**.

### Page 2 — Deeper Analysis (Geographic & Route Mobility)
* **Pickup vs. Dropoff Volume:** Manhattan leads total activity (`~0.35M` pickups), followed by Queens (`~0.13M`) and Brooklyn (`~0.08M`).
* **Net Trip Flow (`Pickups − Dropoffs`):** **Brooklyn (`+12.6K`)** and **Queens (`+4.4K`)** act as net trip origins, while **Bronx (`-6.6K`)** and **Manhattan (`-5.1K`)** experience higher net drop-offs.
* **Service Zone Distribution:** Among `559.7K` mapped drop-offs, **Boro Zone** accounts for **58.5% (327.5K)**, **Yellow Zone** accounts for **37.75% (211.5K)**, and **Airports** account for **3.65% (20.5K)**.
* **Zone Efficiency:** High-volume zones cluster around `$15–$20` average fares, while outer-borough and airport zones exhibit lower volume with higher average fares (`$40–$100+`).

---

## Semantic Model & DAX Highlights

To analyze both pickup and drop-off locations without duplicating `taxi_zone_lookup`, the semantic model (`sm_nyc_green_taxi_2025`) uses an active relationship on `pickup_location_id` and an inactive relationship on `dropoff_location_id` activated via `USERELATIONSHIP`:

```dax
Total Trips = COUNTROWS(gold_nyc_green_taxi_trips)

Dropoff Trips =
CALCULATE(
    [Total Trips],
    USERELATIONSHIP(
        gold_nyc_green_taxi_trips[dropoff_location_id],
        taxi_zone_lookup[LocationID]
    )
)

Net Trip Flow = [Total Trips] - [Dropoff Trips]

```
## Screenshots

<img width="1185" height="667" alt="Screenshot 2026-12-07 at 1 52 18 PM" src="https://github.com/user-attachments/assets/2b25f87d-ab1f-49dd-918f-99e723138b54" />

<img width="1181" height="664" alt="Screenshot 2026-12-07 at 1 52 05 PM" src="https://github.com/user-attachments/assets/feff786a-5f35-47ce-89b6-678a09fb48e9" />

