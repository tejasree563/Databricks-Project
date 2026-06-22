# Data Management 2 Final Project: German Electricity Market Analysis

## Project Overview

This project analyzes the relationship between renewable electricity generation and day-ahead electricity prices in Germany using a **Medallion Architecture** pipeline on Databricks. The analysis demonstrates how wind and solar generation drives down electricity prices through the "merit order effect," a well-documented economic phenomenon in European energy markets.

**Key Finding:** When renewable generation exceeds 70% of the grid mix, day-ahead prices drop to €47/MWh on average, compared to €144/MWh when renewables are below 30%.

---

## Business Objectives

1. **Renewable Share vs. Electricity Price:** Quantify the price discount associated with high renewable penetration
2. **Time-of-Day Pricing Patterns:** Identify daily price cycles driven by solar generation peaks at midday

---

## Architecture

### Medallion Pattern (Bronze → Silver → Gold)

**Bronze Layer (Raw Ingestion)**
- `bronze_electricity_price`: 9,264 hourly records of day-ahead electricity prices (Germany/Luxembourg)
- `bronze_generation`: 35,040+ 15-minute interval records of electricity generation by source (wind, solar, hydro, etc.)

**Silver Layer (Cleaned & Joined)**
- `silver_energy_market`: 8,758 hourly records combining price and generation data, standardized column names, null values handled
- Generation data aggregated from 15-minute to 1-hour resolution to match price granularity

**Gold Layer (Business-Ready Aggregates)**
- `gold_renewable_vs_price`: 4 rows showing average price per renewable share bucket (Low/Medium/High/Very High)
- `gold_hourly_pattern`: 24 rows showing average price and solar output by hour of day

**Dashboard**
- Interactive visualizations showing price vs. renewable share (bar chart) and price vs. solar generation by hour (dual-axis line chart)

**Automation & Refresh**

A Databricks Job orchestrates the entire pipeline and runs daily at **06:00 Central European Time (Germany)**.

Execution order:

1. Bronze Layer (Price CSV + Energy-Charts API ingestion)
2. Silver Layer (Data cleaning and joining)
3. Gold Layer (Business aggregations)
4. Dashboard refresh

This ensures that newly available market and generation data are automatically processed and reflected in dashboard visualizations without manual intervention.

---

## Data Sources

### Source 1: SMARD.de (Bundesnetzagentur - German Federal Network Agency)

**URL:** https://www.smard.de/en/downloadcenter/download-market-data

**Description:** Official German electricity market data platform providing day-ahead electricity market prices for Germany/Luxembourg price zone

**Data Used:**
- **Metric:** Day-ahead prices (€/MWh)
- **Resolution:** Hourly
- **Time Period:** June 1, 2025 – June 21, 2026
- **Source Type:** CSV download (Object Store ingestion)
- **Records:** 9,264 hourly prices

**Citation:**
Bundesnetzagentur für Elektrizität, Gas, Telekommunikation, Post und Eisenbahnen. (2026). SMARD Strommarktdaten. Retrieved from https://www.smard.de/en/downloadcenter/download-market-data

---

### Source 2: Energy-Charts API (Fraunhofer Institute for Solar Energy Systems - ISE)

**URL:** https://api.energy-charts.info

**Description:** Free REST API providing real-time and historical electricity generation data for Germany, broken down by source (wind, solar, hydro, etc.)

**Data Used:**
- **Metrics:** Generation by source (MW), renewable share of generation (%)
- **Resolution:** 15-minute intervals
- **Time Period:** June 1, 2025 – June 21, 2026
- **Source Type:** REST API (live data ingestion)
- **Records:** 35,040+ 15-minute generation measurements

**Citation:**
Fraunhofer Institute for Solar Energy Systems ISE. (2026). Energy Charts API. Open data under CC BY 4.0. Retrieved from https://api.energy-charts.info

---

## Technical Implementation

### Languages & Tools
- **PySpark** for data transformation and aggregation
- **SQL** for analysis and dashboard queries
- **Databricks** platform with serverless compute
- **Delta Lake** for ACID-compliant table storage

### Key Transformations

**Bronze → Silver:**
1. Parse SMARD CSV with German date format (MMM d, yyyy h:mm a) and semicolon separators
2. Fetch generation data from Energy-Charts API in month-long chunks to manage payload size
3. Aggregate 15-minute generation data to hourly resolution using `date_trunc` and `avg()`
4. Inner join price and generation tables on timestamp
5. Clean column names for Delta table compatibility (remove spaces, special characters)

**Silver → Gold:**
1. Bucket renewable share into categories: <30%, 30–50%, 50–70%, >70%
2. Aggregate by bucket and by hour-of-day
3. Calculate average price, generation, and count metrics

### Dynamic Pipeline Design & Automation

The pipeline is designed to automatically detect and process new data:

* Min/max timestamps are extracted from the electricity price dataset.
* Monthly API ranges are dynamically generated from the detected date range.
* Energy-Charts API data is fetched automatically for the corresponding period.
* Generation data is aggregated to hourly resolution and joined with market prices.
* Gold-layer aggregates are rebuilt automatically.

To support continuous updates, a Databricks Job is scheduled to run every day at **06:00 CET (Germany)**. The job executes the Bronze, Silver, and Gold notebooks sequentially and refreshes the dashboard using the latest available data.

This allows the project to function as a semi-automated analytics pipeline rather than a one-time analysis.


---

## Key Findings

### Merit Order Effect in Action

| Renewable Share Bucket | Avg Price (€/MWh) | Hour Count |
|---|---|---|
| Low (<30%) | €144.08 | 340 |
| Medium (30–50%) | €124.09 | 2,408 |
| High (50–70%) | €98.72 | 2,958 |
| Very High (>70%) | €47.23 | 3,052 |

**Interpretation:** A 40+ percentage point increase in renewable generation (from Low to Very High) yields a €97/MWh price reduction, or a 67% discount.

### Daily Price Cycle

- **Night (0–6 AM):** Low solar, prices €80–95/MWh
- **Morning (6–10 AM):** Solar ramps up, prices decline
- **Midday (11 AM–2 PM):** Solar peaks at ~25,000 MW, prices at daily low (~€48/MWh)
- **Evening (6–8 PM):** Solar drops off, demand peaks, prices spike to €120+/MWh
- **Night:** Prices stabilize again

---

## How to Reproduce

1. **Set up Databricks workspace** with serverless compute
2. **Download datasets:**
   - SMARD: https://www.smard.de/en/downloadcenter/download-market-market-data
   - Create notebooks using the provided .py files
3. **Run notebooks in order:** Bronze → Silver → Gold → Dashboard
4. **View results** in Dashboard notebook or Databricks dashboards feature

---

## Testing & Validation

**Testing Procedure:**
1. Download new electricity price data (e.g., extended date range from SMARD)
2. Replace `Electricity_Prices.csv` in Databricks volume
3. Re-run all notebooks in order
4. Verify row counts increase in Bronze/Silver layers
5. Verify dashboard values shift proportionally

**Example:** Original data (Jun 1, 2025 – May 31, 2026) = 8,760 rows. Extended data (Jun 1, 2025 – Jun 21, 2026) = 9,264 rows. Dashboard metrics updated automatically with new June data included.

### Validation of Automatic Updates

To verify that the pipeline correctly processes newly available data, the following test was performed:

| Test Stage       | Price Records | Generation Records |
| ---------------- | ------------- | ------------------ |
| Initial Dataset  | 8,760         | 35,040             |
| Extended Dataset | 9,264         | 37,056+            |

Results:

* Additional electricity price records were added to the source dataset.
* The Bronze layer successfully detected the expanded date range.
* The API ingestion process automatically retrieved generation data for the new period.
* Silver and Gold tables were rebuilt without code changes.
* Dashboard metrics updated automatically after pipeline execution.

Initial dataset before refresh.
![alt text](image-1.png)

Dataset after loading additional June 2026 records.
![alt text](image-2.png)

Automated Databricks job scheduled for daily execution.
![alt text](image-3.png)

Dashboard Before Refresh
![alt text](<Screenshot 2026-06-22 at 00.07.13-2.png>)
![alt text](image-4.png)

Dashboard After Refresh
![alt text](image-5.png)
![alt text](<Screenshot 2026-06-22 at 00.11.08-1.png>)

The successful refresh demonstrates that the pipeline can accommodate new incoming data while preserving data quality and business logic.

---

## Limitations & Future Work

**Current Scope:**
- Analysis limited to Germany/Luxembourg price zone
- Hourly data only (15-minute API data was aggregated to match price granularity)
- 13-month time window

**Potential Enhancements:**
- Add weather data (wind speed, cloud cover) for generation prediction
- Include cross-border flows and congestion pricing
- Extend to intraday market prices (15-minute resolution)
- Forecast next-day prices based on generation forecasts
- Regional breakdown across multiple German price zones

---

## Academic Integrity

This project was developed with the assistance of Claude (Anthropic) as a coding and architectural advisor. See `PROMPTS_AND_AI_TOOL_DISCLOSURE.txt` for detailed disclosure of AI tool usage.

---

## Contact & Attribution

**Student:** Tejasri Elabotharam  
**University:** SRH Campus Hamburg  
**Course:** Data Management 2: Data Curation and Data Management  
**Submission Date:** June 22, 2026

---

## License

This project uses open data:
- SMARD data: Public data from Bundesnetzagentur
- Energy-Charts data: CC BY 4.0 from Fraunhofer ISE

Project code is for educational purposes.
