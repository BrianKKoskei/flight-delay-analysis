# Flight Delay Analysis (`flight-delay-analysis`)

An end-to-end data integration and analytics project built in **Databricks (PySpark & Spark SQL)** examining **2,056,694 domestic commercial flights** to identify when, where, and why arrival delays occur—and how travelers can minimize disruption risk.

---

## Project Overview

Using the federal Department of Transportation (DOT) **15+ minute arrival delay** standard (`arrdelay >= 15`), this project combines raw flight logs with airline, airport, and aircraft reference tables to surface practical patterns across departure times, days of the week, carriers, hubs, and high-traffic corridors.

### Tech Stack
* **Compute & Processing:** Databricks, Apache Spark (PySpark DataFrames & Spark SQL `%sql`)
* **Visualization:** Databricks Built-in Visualizations
* **Version Control:** Databricks Git Folders synced with GitHub

---

## Repository Structure

| Notebook | Purpose & Key Tasks |
| :--- | :--- |
| **`01_load_and_explore.ipynb`** | Ingests the four core CSV datasets (`flights`, `carriers`, `airports`, `planes`), inspects schemas and row counts, and documents data anomalies (`HHMM` time integers, early arrivals where `arrdelay < 0`, string coordinates, and cancellation flags). |
| **`02_clean_and_enrich.ipynb`** | Engineers `dep_hour`, `is_delayed_15`, and `time_of_day` travel windows; performs zero-null left joins across `carriers`, `origin_airports`, and `dest_airports` (2,056,694 rows validated); and runs PySpark and `%sql` summaries across hubs, airlines, and high-volume routes. |
| **`03_visualizations_and_insights.ipynb`** | Rebuilds the enriched view (`flights_enriched_view`) as a standalone pipeline, generates chronological and ranked bar charts (Time of Day, Day of Week, Carrier Reliability, and Top 10 Worst Routes), and documents actionable traveler recommendations. |

---

## Datasets Used

1. **`header_flights.csv` (`2,056,694` rows):** Scheduled and actual departure/arrival times, delays, carriers, flight numbers, origin/destination IATA codes, and cancellation/diversion flags.
2. **`header_carriers.csv`:** Lookup mapping IATA carrier codes (`Code`) to full airline names (`Description`).
3. **`header_airports.csv`:** Lookup mapping IATA airport codes (`iata`) to airport names, cities, states, and coordinates.
4. **`header_planes.csv`:** Aircraft tail-number metadata including manufacturer, model, engine type, and year.

---

## Key Findings

* **Late-Day Snowball Effect:** Arrival delay rates (`15+` min) nearly triple across the day—climbing from **13.3%** (`Early Morning`, `00:00–05:59`) and **14.5%** (`Morning`, `06:00–11:59`) to **24.2%** (`Afternoon`), **32.8%** (`Evening`), and **39.9%** (`Night`, `21:00–23:59`).
* **Weekly Travel Rhythm:** **Friday** is the most delay-prone day (**25.9%** delayed) as business and leisure travel converge, whereas **Saturday** (**19.9%**) and **Wednesday** (**20.5%**) offer the calmest travel windows.
* **New York Airspace Bottleneck:** Among high-traffic routes (`>= 1,000` flights), **8 of the top 10** most delay-prone corridors fly into **Newark (`EWR`)** or **LaGuardia (`LGA`)**, led by **MIA → LGA (43.13% delayed, 21.85 min avg delay)**, **DTW → EWR (41.47%)**, and **ORD → EWR (41.26%)**.
* **Carrier & Hub Differences:** Delay rates vary widely by network structure—from major hub-and-spoke carriers such as **American Airlines (27.97%)**, **Comair (27.49%)**, and **United Air Lines (26.82%)** down to regional island networks like **Hawaiian Airlines (8.8%)** and **Aloha Airlines (5.1%)**.

---

## Actionable Traveler Takeaways

1. **Fly Early:** Prioritize morning departures to avoid cascading aircraft rotation delays later in the day.
2. **Choose Off-Peak Days:** Target **Saturday** or **Wednesday** flights over **Friday** afternoon/evening departures when schedules allow.
3. **Buffer NYC & Mega-Hub Connections:** Allow extra connection time when routing through **Newark (`EWR`)**, **LaGuardia (`LGA`)**, or **Chicago O'Hare (`ORD`)**.

---

## How to Run

1. Upload the four source CSV files to `/Volumes/workspace/default/flight_data/` in Databricks.
2. Clone this repository into a **Databricks Git Folder**.
3. Run the notebooks in sequence (`01_load_and_explore` → `02_clean_and_enrich` → `03_visualizations_and_insights`), or run `03_visualizations_and_insights` standalone.
4.
