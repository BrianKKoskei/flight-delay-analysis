<<<<<<< Updated upstream
# Flight Delay Analysis (`flight-delay-analysis`)

An end-to-end data integration and analytics project built in **Databricks (PySpark & Spark SQL)** examining **2,056,694 domestic commercial flights** to identify when, where, and why arrival delays occur—and how travelers can minimize disruption risk.
=======
# Support Ticket Escalation Mining

An end-to-end data mining pipeline on synthetic customer support ticket data (`3,000` cleaned records from `3,030` raw rows) designed to uncover operational drivers of ticket escalations (`is_escalated = 1`) and evaluate predictive triage models.
>>>>>>> Stashed changes

---

## Project Overview

<<<<<<< Updated upstream
Using the federal Department of Transportation (DOT) **15+ minute arrival delay** standard (`arrdelay >= 15`), this project combines raw flight logs with airline, airport, and aircraft reference tables to surface practical patterns across departure times, days of the week, carriers, hubs, and high-traffic corridors.

### Tech Stack
* **Compute & Processing:** Databricks, Apache Spark (PySpark DataFrames & Spark SQL `%sql`)
* **Visualization:** Databricks Built-in Visualizations
* **Version Control:** Databricks Git Folders synced with GitHub
=======
Customer support escalations consume senior specialist and engineering capacity while signaling friction in the customer journey. Across the cleaned dataset, the baseline escalation rate is **17.43%** (`523` of `3,000` tickets).

This project implements a five-stage workflow:
1. **Synthetic Data Generation (`src/generate_data.py`):** Simulates 3,030 raw support tickets across 5 categories, 5 product modules, 3 platforms, 4 channels, and 4 priority tiers, including realistic data imperfections (duplicates, formatting inconsistencies, and missing initial response timestamps).
2. **Data Cleaning & Feature Engineering (`src/clean_data.py`):** Deduplicates records down to 3,000 tickets, standardizes labels, preserves raw `first_response_at` timestamps for auditability while adding `is_missing_response`, imputes missing `response_time_mins` using priority-level medians, and extracts `hour_created` and `day_of_week`.
3. **Exploratory Data Analysis (`src/eda.py`):** Audits distributions, right-skewed response latency (120-minute slow-response threshold), correlations, and segment escalation rates, generating summary statistics and visualizations.
4. **Association Rule Mining (`src/mine_rules.py`):** Discretizes response times and creation hours into interpretable bins and applies **FP-Growth** (`min_support = 0.02`, `lift >= 1.05`) across all 3,000 tickets, mining **35 escalation rules** predicting `is_escalated=1`.
5. **Supervised Classification (`src/train_classifier.py`):** Evaluates **Logistic Regression** and **Random Forest** classifiers using a stratified 80/20 split, `ColumnTransformer` preprocessing (`StandardScaler` + `OneHotEncoder`), and `class_weight="balanced"`.
>>>>>>> Stashed changes

---

## Repository Structure

<<<<<<< Updated upstream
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
=======
```text
support-ticket-mining/
├── data/
│   ├── raw/                        # Raw generated dataset (3,030 rows)
│   └── processed/                  # Cleaned dataset (support_tickets_clean.csv, 3,000 rows)
├── reports/
│   ├── eda_counts_category_priority.png
│   ├── eda_response_time_dist.png
│   ├── eda_escalation_heatmap.png
│   ├── eda_summary.md
│   ├── escalation_rules.csv        # All 35 FP-Growth rules predicting is_escalated=1
│   ├── association_rules.md        # Formatted summary of top rules sorted by lift
│   ├── classification_results.md   # Test metrics and Random Forest feature importances
│   └── final_report.md             # End-to-end technical project report
├── src/
│   ├── generate_data.py
│   ├── clean_data.py
│   ├── eda.py
│   ├── mine_rules.py
│   └── train_classifier.py
├── requirements.txt
└── README.md

Key Analytical Findings
1. Exploratory Data Analysis
 * Ticket Mix (3,000 cleaned rows): Technical (1,011), Billing (836), Account (478), Shipping (405), and Feature_Request (270).
 * Checkout + iOS Hotspot: Cross-tabulating product module by platform revealed a 29.0% escalation rate for Checkout tickets on iOS, compared with roughly 14.7%–18.9% across other combinations.
 * Response-Time Skew: First response durations are heavily right-skewed; tickets exceeding the 120-minute threshold escalate noticeably more often than faster responses.
2. Top FP-Growth Association Rules (is_escalated = 1)
Mined across all 3,000 tickets (min_support = 0.02, lift >= 1.05, baseline escalation rate 17.43%):
| Antecedent(s) | Support | Confidence | Lift | Operational Interpretation |
|---|---|---|---|---|
| priority=Critical | 0.038 | 0.415 | 2.381 | Critical urgency tickets escalate at ~2.38x the baseline rate |
| response_time_bin=slow_>120m | 0.035 | 0.293 | 1.680 | Delayed initial replies (>120 mins) sharply raise escalation risk |
| platform=iOS, product_module=Checkout | 0.021 | 0.290 | 1.662 | Confirms iOS checkout friction as a high-lift escalation driver |
| priority=High | 0.049 | 0.261 | 1.495 | High-priority tickets escalate ~1.50x more often than average |
| category=Billing, channel=Chat | 0.023 | 0.258 | 1.482 | Live-chat billing inquiries show elevated escalation risk |
3. Classification Model Evaluation (Stratified 80/20 Test Split)
| Model | ROC-AUC | Precision (Class 1) | Recall (Class 1) | F1-Score (Class 1) |
|---|---|---|---|---|
| Logistic Regression | 0.6961 | 0.2889 | 0.6190 | 0.3939 |
| Random Forest | 0.6540 | 0.3012 | 0.2381 | 0.2660 |
Logistic Regression provides stronger overall discrimination and escalation recall (61.9%), making it better suited for early triage flagging where catching at-risk tickets is prioritized.
How to Reproduce
 * Clone the repository and set up a virtual environment:
   git clone [https://github.com/BrianKKoskei/support-ticket-mining.git](https://github.com/BrianKKoskei/support-ticket-mining.git)
cd support-ticket-mining
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

 * Run the pipeline end-to-end:
   python3 src/generate_data.py
python3 src/clean_data.py
python3 src/eda.py
python3 src/mine_rules.py
python3 src/train_classifier.py

Recommendations
 * Audit iOS Checkout Flows: Investigate mobile payment, session, and UI errors behind the 29.0% Checkout + iOS escalation spike.
 * Enforce Fast-Lane SLAs: Route Critical and High priority tickets quickly to prevent first-response delays beyond 120 minutes.
 * Equip Billing Chat Agents: Provide streamlined refund/billing playbooks and warm handoff paths for live-chat billing tickets.
 * Use Model Scores for Triage Support: Surface Logistic Regression risk probabilities to help queue leads prioritize tickets early.
>>>>>>> Stashed changes
