<<<<<<< Updated upstream

=======
# Flight Delay Analysis (`flight-delay-analysis`)

An end-to-end data integration and analytics project built on **Databricks (PySpark & Spark SQL)** analyzing **2,056,694 domestic commercial flights** across the United States to identify when, where, and why arrival delays occur—and provide clear, data-backed insights for travelers and planners.

---

## Project Overview

Using the U.S. Department of Transportation (DOT) **15+ minute arrival delay** standard (`arrdelay >= 15`), this project integrates flight operational records with airline, airport, and aircraft reference data to evaluate delay patterns across:

* **Time of Day** (`Early Morning`, `Morning`, `Afternoon`, `Evening`, `Night`)
* **Day of the Week** (`Mon` through `Sun`)
* **Commercial Carriers** (delay rates and average arrival delays across airlines)
* **High-Traffic Routes & Hubs** (corridors with at least `1,000` scheduled flights, including major hubs such as `ORD` and New York metro airports `EWR` and `LGA`)

### Tech Stack & Tooling

* **Platform & Compute:** Databricks (PySpark DataFrames & Spark SQL `%sql`)
* **Storage:** Databricks Unity Catalog Volumes (`/Volumes/workspace/default/flight_data/`)
* **Visualization:** Databricks Built-in Visualizations
* **Version Control & Packaging:** Databricks Git Folders synced with GitHub (`main` branch) and `.dbc` archive export

---

## Repository Structure

| File / Notebook | Description |
| :--- | :--- |
| **`01_load_and_explore.ipynb`** | Loads the raw CSV datasets, inspects schemas and row counts, checks missing/null arrival delays and cancellation flags, previews sample rows, and documents data quirks (`HHMM` military time integers, negative delay values indicating early arrivals, and string coordinates). |
| **`02_clean_and_enrich.ipynb`** | Engineers `dep_hour`, `is_delayed_15`, and `time_of_day`; creates aliased `origin_airports` and `dest_airports` lookup subsets; executes left joins with `carriers` and airport tables across all `2,056,694` rows with zero missing lookup matches; registers `flights_enriched_view`; and runs PySpark and `%sql` summaries. |
| **`03_visualizations_and_insights.ipynb`** | Provides a standalone setup block rebuilding `flights_enriched_view` in a fresh Spark session, creates chronological and ranked visualizations (Time of Day, Day of Week, Carrier Performance, and Top 10 Worst High-Volume Routes), and summarizes key traveler takeaways. |
| **`README.md`** | Project documentation, architecture summary, key findings, and setup/execution instructions. |

---

## Source Datasets

All raw CSV files reside in `/Volumes/workspace/default/flight_data/`:

* **`header_flights.csv` (`2,056,694` rows):** Core flight records including scheduled/actual departure and arrival times, departure and arrival delays (`depdelay`, `arrdelay`), carrier codes (`uniquecarrier`), flight numbers (`flightnum`), tail numbers (`tailnum`), origin and destination IATA codes (`origin`, `dest`), distance, taxi times, and cancellation/diversion indicators.
* **`header_carriers.csv` (`1,491` rows):** Lookup mapping carrier codes (`Code`) to full airline names (`Description`).
* **`header_airports.csv` (`3,376` rows):** Lookup mapping airport IATA codes (`iata`) to facility names, cities, states, and coordinates.
* **`header_planes.csv`:** Aircraft registry metadata including manufacturer, model, engine type, and manufacture year.

---

## Key Analytical Findings

* **Late-Day Delay Escalation:** Delay probability (`arrdelay >= 15`) rises sharply from **Early Morning (~13.3%)** and **Morning (~14.5%)** through **Afternoon (~24.2%)** and **Evening (~32.8%)**, peaking at **Night (~39.9%)** as aircraft rotations and weather/airspace holdbacks compound across the day.
* **Weekly Travel Pattern:** **Friday** sees the highest delay rate (**~25.9%**) as business and weekend leisure demand overlap, whereas **Saturday** (**~19.9%**) and **Wednesday** (**~20.5%**) experience noticeably lower delay rates.
* **New York Airspace Bottleneck:** Among high-traffic routes (`>= 1,000` flights), **8 of the top 10** most delay-prone routes arrive at **Newark (`EWR`)** or **LaGuardia (`LGA`)**, led by **MIA -> LGA (43.13% delayed, 21.85 min average arrival delay)**, **DTW -> EWR (41.47%)**, and **ORD -> EWR (41.26%)**.
* **Carrier & Hub Differences:** Delay performance varies substantially across carriers and hubs—from major network carriers such as **American Airlines (27.97% delayed, 12.50 min average delay)**, **Comair (27.49%, 11.50 min)**, and **United Air Lines (26.82%, 11.12 min)** down to island carriers like **Hawaiian Airlines (~8.8%)** and **Aloha Airlines (~5.1%)**.

---

## How to Run the Project

1. **Upload Source Data:** Place `header_flights.csv`, `header_carriers.csv`, `header_airports.csv`, and `header_planes.csv` into `/Volumes/workspace/default/flight_data/` in your Databricks workspace.
2. **Sync Repository:** Clone this repository into a **Databricks Git Folder** (`https://github.com/BrianKKoskei/flight-delay-analysis`).
3. **Execute Notebooks:**
   * Run **`01_load_and_explore`** to inspect schemas, row counts, and data anomalies.
   * Run **`02_clean_and_enrich`** to engineer features, run zero-null joins, register `flights_enriched_view`, and execute SQL summaries.
   * Run **`03_visualizations_and_insights`** to initialize the view independently and generate the visualizations and insights.

---

## Submission Artifacts

* **GitHub Repository:** [https://github.com/BrianKKoskei/flight-delay-analysis](https://github.com/BrianKKoskei/flight-delay-analysis)
* **Databricks Archive (`.dbc`):** Exported from the `flight-delay-analysis` workspace folder for external sharing and archive submission.
*
>>>>>>> Stashed changes
