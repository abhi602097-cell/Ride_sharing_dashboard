# Ride-Sharing Operations & Marketplace Liquidity

**Author:** A. Abhisri
**Role:** Data Science / Product Analyst 
**Tools Used:** Python (Pandas), SQL (DuckDB), Power BI, Geospatial Analytics

## 📌 Executive Summary
Optimized ride-sharing marketplace liquidity by processing 1M+ rows of NYC Taxi data. Engineered custom supply-demand ratio metrics to identify structural imbalances and designed a dynamic Power BI operations dashboard to guide pricing and dispatch strategies.

## 🧠 Core Methodology
1. **Demand Simulation:** Extracted peak-hour request volumes and utilized `tip_amount = 0` on credit card transactions as a proxy metric for "Marketplace Friction" (service failure).
2. **Supply Proxy Engineering:** Mapped high-resolution coordinate grids (100m^2) and calculated temporal drop-off volumes to simulate available vehicle supply.
3. **Liquidity Categorization:** Developed an automated scoring system to classify regional grids as *Balanced*, *Undersupplied*, or *Oversupplied*.

## 💡 Key Product Interventions Proposed
* **Pre-emptive Surge:** Identified a severe supply deficit at LaGuardia Airport at 23:00 (S/D Ratio: 0.00). Recommended targeted 'Deadhead Subsidies' to pull empty vehicles toward the terminal before peak arrival times.
* **Friction-Reduction:** Mapped high-friction drop-off zones in midtown Manhattan. Recommended dynamic surge caps in these areas, as organic vehicle liquidity is already sufficient to meet demand without artificially inflating prices.